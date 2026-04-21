# Logical → Physical Address Translation Demo

An interactive JavaScript demo for teaching **paging-based virtual memory** in an undergraduate Operating Systems course.

**Live demo:** (will be filled in after deployment)

## What it shows

- A program's **logical address space** (0–31 bytes) split into 4 pages of 8 bytes each.
- A **page table** that maps each logical page to a (non-contiguous) physical frame.
- **Physical main memory** (RAM) laid out as 8 frames × 8 bytes.
- The **step-by-step translation**:
  1. Split logical address into page number `p` and offset `d`.
  2. Look up frame `f = PageTable[p]`.
  3. Compute physical address = `f × page_size + d` (or concatenate bits of `f` with `d`).

## Configuration (editable in `index.html`)

| Parameter        | Value                              |
|------------------|-----------------------------------|
| Page size        | 8 bytes (3 offset bits)            |
| Logical space    | 32 bytes / 4 pages (2 page bits)   |
| Physical memory  | 64 bytes / 8 frames                |
| Page table       | `[5, 2, 7, 0]` (page → frame)      |

## How to use in class

1. Enter a logical address (0–31) or drag the slider.
2. Click **Translate** to animate the conversion.
3. Click **Auto Demo** to cycle through sample addresses automatically.
4. Adjust the **Speed** slider to slow it down for explanation.

## Running locally

Just open `index.html` in any browser — no build, no dependencies.

```bash
open index.html
```

## License

MIT — use freely in your classroom.
