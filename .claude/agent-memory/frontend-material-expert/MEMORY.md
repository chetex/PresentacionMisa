# Proyecto: Preparador de Liturgia Dominical

## Stack
- Next.js (App Router) + React + TypeScript
- MUI v7 (Material UI) with custom theme
- Tailwind CSS
- pdfjs-dist (PDF parsing)
- pptxgenjs (PowerPoint generation)
- @dnd-kit/core + @dnd-kit/sortable (drag and drop)

## Theme (Light - Material Design)
- Primary: `#5E35B1` (Deep Purple 600)
- Secondary: `#2E7D32` (Green 800)
- Background default: `#F3F0F9`
- Background paper: `#FFFFFF`
- Headings font: `'Playfair Display', Georgia, serif`
- Body font: `'Inter', -apple-system, sans-serif`
- Buttons: borderRadius 28px, textTransform none, letterSpacing 0.04em

## Key Architecture
- Theme: `src/lib/theme.ts` (exported as `sacredTheme`)
- Provider: `src/components/MuiProvider.tsx` (DO NOT MODIFY)
- Types: `src/types/index.ts` (DO NOT MODIFY)
- Date utils: `src/lib/dateUtils.ts` (DO NOT MODIFY)
- Mass sections: `src/lib/massSections.ts` (DO NOT MODIFY)
- API: `src/app/api/gospel/route.ts` (DO NOT MODIFY)

## Component Structure
- Header.tsx - MUI AppBar, static, transparent
- PdfLoader.tsx - PDF upload + MUI Dialog for song selection
- LiturgyBoard.tsx - DndContext wrapper, grid layout
- DroppableContainer.tsx - Section drop zones with color-coded headers
- SongCard.tsx - Draggable card with useSortable
- GospelLoader.tsx - Gospel fetch + MUI Dialog (fixed z-index issue)
- PowerPointGenerator.tsx - PPTX generation with light theme

## PPTX Theme
- Cover: Unsplash cathedral image with white overlay, purple cross/title
- Sections: Light pastel backgrounds matching section colors
- Content: White warm (#FFFEF7), Georgia font, colored top bar
- Section colors: ritos-iniciales=#EDE7F6, liturgia-palabra=#E8F5E9, liturgia-eucaristica=#F3E5F5, ritos-finales=#FFF3E0

## Important Notes
- All interactive components need `'use client'` directive
- Gospel modal was previously broken (z-index issue) - fixed by using MUI Dialog
- Font imports in globals.css: Playfair Display + Inter from Google Fonts
