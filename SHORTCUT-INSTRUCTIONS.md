# Packing List Shortcut Instructions

Build this Shortcut in the Shortcuts app on macOS or iOS.

## Shortcut Setup

1. **Create new Shortcut** named "Print Packing List"
2. **Set to receive:** Rich Text, from Share Sheet
3. **Also enable:** "Show in Share Sheet"

## Actions (in order)

### 1. Make HTML from Rich Text
- Action: **Make HTML from Rich Text**
- Input: Shortcut Input
- Make Full Document: OFF

### 2. Set Variable
- Action: **Set Variable**
- Name: `contentHTML`
- Input: HTML from Rich Text

### 3. Create Full HTML with Two-Column CSS
- Action: **Text**
- Content: (paste the entire HTML template below)

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Packing List</title>
  <style>
    * { box-sizing: border-box; }
    body {
      font-family: 'Menlo', 'Inconsolata', monospace;
      font-size: 12pt;
      margin: 0;
      padding: 0.5in;
      column-count: 2;
      column-gap: 0.4in;
    }
    h1 {
      font-size: 16pt;
      margin: 0 0 0.5em 0;
      column-span: all;
    }
    h2 {
      font-size: 14pt;
      margin: 0.8em 0 0.3em 0;
      break-after: avoid;
    }
    h3 {
      font-size: 12pt;
      margin: 0.8em 0 0.3em 0;
      break-after: avoid;
    }
    ul, ol {
      margin: 0 0 0.5em 0;
      padding-left: 1.2em;
      break-inside: avoid;
    }
    li { margin: 0.15em 0; line-height: 1.3; }
    @media print {
      body { padding: 0.25in; }
      @page { size: letter; margin: 0.5in; }
    }
  </style>
</head>
<body>
{{contentHTML}}
</body>
</html>
```

### 4. Save File
- Action: **Save File**
- Input: Text (from previous action)
- Ask Where to Save: OFF
- Destination Path: `Shortcuts/packing-list.html`
- Overwrite If File Exists: ON

### 5. Quick Look
- Action: **Quick Look**
- Input: Saved File

## Usage

1. Open Notes app
2. Open your trip-specific packing list
3. Select All (Cmd+A or tap and hold → Select All)
4. Tap Share
5. Select "Print Packing List" shortcut
6. Preview appears → tap the Share icon → Print

## Alternative: Open in Safari for Printing

Replace steps 4-5 with:

- Action: **Save File** (same settings as above)
- Action: **Open File**
- Input: Saved File

Then print from Safari (Cmd+P or Share → Print).

## Troubleshooting

**Font not loading?**
- Menlo is built into macOS/iOS, so it should always work
- If you want Inconsolata, add this line at the top of the `<style>` block:
  `@import url('https://fonts.googleapis.com/css2?family=Inconsolata:wght@400;700&display=swap');`

**Content overflowing one page?**
- Reduce `font-size` in the CSS from `12pt` to `11pt` or `10pt`

**Checklists not showing checkboxes?**
- Notes.app checklists convert to plain lists in HTML
- The checkboxes are visual only in Notes; they become bullet points when shared
