---
version: "alpha"
name: "Goodwill Ambassador Instructor Profiles"
description: "Traditional Chinese student-facing page for Rotary District 3490 goodwill ambassador training instructor bios."

colors:
  primary: "#47263F"
  on-primary: "#FFFFFF"
  secondary: "#1F6B63"
  on-secondary: "#FFFFFF"
  accent: "#B44A76"
  on-accent: "#FFFFFF"
  background: "#F7F8F4"
  surface: "#FFFFFF"
  surface-muted: "#EEF5F1"
  border: "#D7D9D2"
  text: "#181417"
  text-muted: "#4F4950"
  warning: "#9A7A3F"

typography:
  h1:
    fontFamily: "Noto Sans TC"
    fontSize: "clamp(2.4rem, 8vw, 5.8rem)"
    fontWeight: 700
    lineHeight: 1.08
    letterSpacing: "0"
  h2:
    fontFamily: "Noto Sans TC"
    fontSize: "clamp(1.7rem, 4vw, 2.8rem)"
    fontWeight: 700
    lineHeight: 1.25
    letterSpacing: "0"
  body-md:
    fontFamily: "Noto Sans TC"
    fontSize: "1rem"
    fontWeight: 400
    lineHeight: 1.7
    letterSpacing: "0"
  label:
    fontFamily: "Noto Sans TC"
    fontSize: "0.9rem"
    fontWeight: 700
    lineHeight: 1.4
    letterSpacing: "0"

spacing:
  xs: "4px"
  sm: "8px"
  md: "16px"
  lg: "24px"
  xl: "32px"
  2xl: "48px"

rounded:
  sm: "4px"
  md: "8px"

components:
  card:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.text}"
    rounded: "{rounded.md}"
    border: "1px solid {colors.border}"
  tag:
    backgroundColor: "{colors.surface-muted}"
    textColor: "{colors.secondary}"
    rounded: "{rounded.sm}"
---

## Overview

The page is a student-facing introduction for Taiwan Rotary and Rotaract learners who need a quick, welcoming way to recognize the two instructors before training. It should feel formal, trustworthy, and warm without sounding like an internal research memo.

## Visual Direction

Use the existing goodwill ambassador recruitment poster as a real project visual cue, but keep the reading surface clean. The palette uses deep plum for formality, teal for service and operational clarity, rose for section emphasis, and white surfaces for legible bios. Beige/brown from the poster is present only through imagery, not as the whole UI palette.

## Layout

Mobile readers should see the program purpose, both instructor names, and the first profile without horizontal scrolling. Cards are used only for instructor profiles. The page avoids nested cards, decorative blobs, and hard Chinese line breaks.

## Components

Instructor cards combine photo, role, student-facing summary, class focus, and teaching or professional experience. Research sources stay in project metadata instead of appearing as a reader-facing section.

## Verification

Manual checks required before final delivery: desktop viewport, mobile viewport around 390px, image rendering, no text overflow, noindex meta/header, and Vercel production route.
