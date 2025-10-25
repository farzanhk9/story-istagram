#!/usr/bin/env python3
# File: story_maker.py

import argparse, os
from typing import Tuple, List, Optional
from PIL import Image, ImageDraw, ImageFont, ImageFilter

def parse_color(c: str) -> Tuple[int,int,int]:
    c = c.strip()
    if c.startswith("#"):
        c = c.lstrip("#")
        if len(c) == 3:
            c = "".join([ch*2 for ch in c])
        return tuple(int(c[i:i+2], 16) for i in (0,2,4))
    if "," in c:
        parts = [int(p) for p in c.split(",")]
        return (parts[0], parts[1], parts[2])
    named = {
        "white": (255,255,255), "black": (0,0,0),
        "gray": (128,128,128), "red": (255,0,0),
        "green": (0,200,0), "blue": (0,122,255)
    }
    return named.get(c.lower(), (255,255,255))

def load_font(path: Optional[str], size: int) -> ImageFont.FreeTypeFont:
    if path and os.path.exists(path):
        return ImageFont.truetype(path, size=size)
    for candidate in ["arial.ttf", "DejaVuSans.ttf"]:
        try:
            return ImageFont.truetype(candidate, size=size)
        except Exception:
            continue
    return ImageFont.load_default()

def make_gradient(size: Tuple[int,int], colors: List[Tuple[int,int,int]]) -> Image.Image:
    w,h = size
    base = Image.new("RGB", (w,h), colors[0])
    top = Image.new("RGB", (w,h), colors[-1])
    mask = Image.new("L", (w,h))
    draw = ImageDraw.Draw(mask)
    for i in range(h):
        val = int(255 * (i / (h-1)))
        draw.line([(0,i),(w,i)], fill=val)
    return Image.composite(top, base, mask)

def place_logo(img: Image.Image, logo_path: str, pos: str, scale: float, margin: int):
    if not logo_path or not os.path.exists(logo_path): return
    logo = Image.open(logo_path).convert("RGBA")
    max_w = int(img.width * scale)
    ratio = max_w / logo.width
    logo = logo.resize((int(logo.width*ratio), int(logo.height*ratio)), Image.LANCZOS)
    positions = {
        "top-left": (margin, margin),
        "top-right": (img.width - logo.width - margin, margin),
        "bottom-left": (margin, img.height - logo.height - margin),
        "bottom-right": (img.width - logo.width - margin, img.height - logo.height - margin)
    }
    img.alpha_composite(logo, positions.get(pos, positions["bottom-right"]))

def wrap_text(draw, text, font, max_width):
    words = text.split(" ")
    lines, line = [], ""
    for w in words:
        test = (line + " " + w).strip()
        if draw.textlength(test, font=font) <= max_width:
            line = test
        else:
            if line: lines.append(line)
            line = w
    if line: lines.append(line)
    return lines

def draw_centered_text(img, text, font, fill, y_center, max_width, line_spacing=1.3):
    draw = ImageDraw.Draw(img)
    lines = wrap_text(draw, text, font, max_width)
    line_heights = [font.getbbox(l)[3]-font.getbbox(l)[1] for l in lines]
    total_h = int(sum(line_heights) + (len(lines)-1)*(line_heights[0]*(line_spacing-1)))
    y = y_center - total_h//2
    for line in lines:
        w = draw.textlength(line, font=font)
        x = img.width//2 - int(w//2)
        draw.text((x,y), line, font=font, fill=fill)
        y += int(font.size*line_spacing)
    return y

def build_image(args):
    CANVAS = (1080,1920)
    if args.bg_type == "image" and args.bg_image and os.path.exists(args.bg_image):
        bg = Image.open(args.bg_image).convert("RGB").resize(CANVAS, Image.LANCZOS)
        if args.bg_blur > 0:
            bg = bg.filter(ImageFilter.GaussianBlur(args.bg_blur))
    else:
        colors = [parse_color(c) for c in args.grad_colors.split(",")]
        bg = make_gradient(CANVAS, colors)

    img = bg.convert("RGBA")

    if args.overlay_alpha > 0:
        overlay = Image.new("RGBA", CANVAS, (*parse_color(args.overlay_color), args.overlay_alpha))
        img = Image.alpha_composite(img, overlay)

    title_font = load_font(args.title_font, args.title_size)
    subtitle_font = load_font(args.subtitle_font or args.title_font, args.subtitle_size)
    cta_font = load_font(args.cta_font or args.title_font, args.cta_size)

    max_text_w = CANVAS[0] - 200

    draw_centered_text(img, args.title, title_font, parse_color(args.title_color),
                       int(CANVAS[1]*args.title_y), max_text_w)
    draw_centered_text(img, args.subtitle, subtitle_font, parse_color(args.subtitle_color),
                       int(CANVAS[1]*args.subtitle_y), max_text_w)

    if args.cta:
        btn_w = int(CANVAS[0]*0.7)
        btn_h = int(args.cta_size*2)
        btn_x = (CANVAS[0]-btn_w)//2
        btn_y = int(CANVAS[1]*args.cta_y) - btn_h//2
        button = Image.new("RGBA", (btn_w, btn_h), (0,0,0,0))
        bd = ImageDraw.Draw(button)
        radius = int(btn_h*0.5)
        bd.rounded_rectangle([0,0,btn_w,btn_h], radius=radius,
                             fill=(*parse_color(args.cta_bg), args.cta_bg_alpha))
        img.alpha_composite(button, (btn_x, btn_y))
        draw = ImageDraw.Draw(img)
        tw = draw.textlength(args.cta, font=cta_font)
        draw.text((CANVAS[0]//2 - tw//2, btn_y + btn_h//3),
                  args.cta, font=cta_font, fill=parse_color(args.cta_color))

    if args.logo:
        place_logo(img, args.logo, args.logo_pos, args.logo_scale, args.logo_margin)

    return img

def build_video(args):
    try:
        from moviepy.editor import ImageClip, concatenate_videoclips
    except Exception:
        raise SystemExit("⚠️ MoviePy is required for video mode. Install it with: pip install moviepy")
    base = build_image(args)
    img_rgb = base.convert("RGB")
    clip = ImageClip(img_rgb).set_duration(args.duration).fadein(0.5).fadeout(0.5)
    clip.write_videofile(args.output, fps=args.fps, codec="libx264", audio=False)

def main():

