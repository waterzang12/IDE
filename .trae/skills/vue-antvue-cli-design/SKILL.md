---
name: "vue-antvue-cli-design"
description: "Provides design system guidelines for Vue + Ant Design Vue CLI-style dark theme interface. Invoke when implementing or modifying UI components in this project to ensure design consistency."
---

# Vue + AntVue CLI Design System

This skill defines the design system specifications for a CLI-style dark theme interface using Vue 3 + Ant Design Vue.

## Color Palette

### Primary Colors
- **Primary Blue**: `#3d69d9` - Primary buttons, active states
- **Primary Light**: `#4a6dc8` - Cancel button text
- **Primary Border**: `#314b8e` - Cancel button border

### Background Colors
- **Main Background**: `#181718` - Page background
- **Card Background**: `#1e202b` - Settings panel
- **Input Background**: `#191a22` - Form inputs
- **Tab Background**: `#202228` - Tab items
- **Sidebar Background**: `#181718` - Left sidebar

### Text Colors
- **Primary Text**: `#c4cbda` - Main text
- **Secondary Text**: `#9099ac` - Secondary/menu text
- **Muted Text**: `#667087` - Inactive tab text
- **Tab Active Text**: `#BDC3D1` - Active tab text
- **Label Text**: `#DDE7FF` - Form labels
- **Placeholder Text**: `#374975` - Input placeholders
- **Highlight Text**: `#8AADFF` - Dropdown selected text
- **Title Text**: `#ced8f3` - Panel titles
- **Accent Text**: `#59ffd0` - Section titles (green)

### Border/Divider Colors
- **Primary Border**: `#3c3c4a` - Main dividers
- **Secondary Border**: `#2a2f3c` - Card dividers
- **Light Border**: `#2A2F3C` - Panel header borders

### State Colors
- **Selected Background**: `#20273A` - Menu selected
- **Selected Sidebar**: `#222D48` - Submenu selected
- **Hover Background**: `#252836` - Menu hover
- **Dropdown Background**: `#20223A` - Dropdown menu
- **Dropdown Highlight**: `#232743` - Dropdown hover
- **Dropdown Selected**: `#262A48` - Dropdown selected
- **Active Indicator**: `#59FFD0` - Left border indicator

### Icon Colors
- **Folder Icon**: `#4E79D8` - Password input icon
- **Close Icon**: `#9099ac` - Terminal close

## Typography

### Font Family
- **Primary**: `'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif`
- **Monospace**: `'Consolas', monospace` - Terminal content

### Font Sizes
- **Body**: `14px` - Default text
- **Title**: `14px` - Panel titles (bold)
- **Menu**: `14px` - Navigation items
- **Tab**: `14px` - Tab labels
- **Label**: `14px` - Form labels
- **Button**: `14px` - Button text
- **Terminal**: `14px` - Terminal output

### Font Weights
- **Regular**: `400` - Normal text
- **Medium**: `500` - Menu items, tabs
- **Bold**: `700` - Titles, section headers

## Spacing & Layout

### Page Layout
- **Top Bar Height**: `48px`
- **Icon Sidebar Width**: `64px`
- **File Sidebar Width**: `240px`
- **Main Content**: Flexible

### Component Spacing
- **Card Padding**: `20px`
- **Form Row Gap**: `14px`
- **Form Label Padding**: `10px` bottom
- **Tab Padding**: `0 12px`
- **Tab Height**: `40px`
- **Tab Min Width**: `124px` (inactive), auto (active)
- **Tab Gap**: `12px`
- **Menu Item Height**: `32px`
- **Menu Item Margin**: `0 10px`
- **Input Height**: `38px`
- **Button Height**: `32px`
- **Button Min Width**: `70px`

### Border Radius
- **Cards**: `6px`
- **Tabs**: `8px`
- **Inputs**: `4px`
- **Buttons**: `4px`
- **Menu Items**: `4px`

## Component Specifications

### Top Menu Bar
- Background: `#181718`
- Border bottom: `2px solid #3c3c4a`
- Height: `48px`
- Menu item padding: `0 12px`
- No selected background

### Left Sidebar
- Background: `#181718`
- Border right: `2px solid #3c3c4a`
- Section title color: `#59ffd0` (green)
- Selected item: `#20273A` background + `#59FFD0` left border
- Submenu selected: `#222D48` background

### Tabs
- Background: `#202228`
- Border radius: `8px`
- Height: `40px`
- Inactive text: `#667087`
- Active text: `#BDC3D1`
- Active tab width: auto (fit content)
- Inactive tab min-width: `124px`
- Close icon: `20px × 20px`

### Form Inputs
- Background: `#191a22`
- Border: none
- Border radius: `4px`
- Height: `38px`
- Placeholder color: `#374975`
- Text color: `#374975`

### Dropdown Select
- Dropdown background: `#20223A`
- Item text: `#8AADFF`
- Hover background: `#232743`
- Selected background: `#262A48`

### Buttons
**Primary Button**
- Background: `#3d69d9`
- Text: `#fffefb`
- Border: none
- Border radius: `4px`
- Height: `32px`
- Font size: `14px`

**Cancel Button**
- Background: transparent
- Border: `1px solid #314b8e`
- Text: `#4a6dc8`
- Border radius: `4px`
- Height: `32px`
- Font size: `14px`

### Terminal Panel
- Background: `#181718`
- Border top: `2px solid #3c3c4a`
- Min height: `240px`
- Tab text: `#9099ac` (inactive), `#c4cbda` (active)
- Content font: `14px Consolas`

## Implementation Notes

1. Use `!important` for overriding Ant Design Vue default styles
2. Use deep selectors (`.class .ant-component`) for component styling
3. Use global selectors (`.ant-select-dropdown`) for portal-rendered components
4. All text should use `Inter` font family
5. Maintain consistent spacing using the defined values
6. Use flexbox for layout alignment
7. Ensure proper overflow handling for text content
