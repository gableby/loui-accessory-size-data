# Accessory sizing reference data

Five plain CSV tables for belt length, belt width, hat size, and scarf weight. They exist because the numbers in product listings are usually unexplained: "size 8" means four different things depending on where the item was made, and a scarf sold as "19 momme" is just a scarf sold as "82 GSM" with a different label.

Measured and written by [Loui](https://louishop.com), a small accessories shop shipping to the US.

## Files

| File | What it answers | Rows |
|---|---|---|
| `data/belt-length-by-waist.csv` | Given your waist, what belt length do you buy? | 13 + header |
| `data/belt-width-by-style.csv` | Which belt width suits which outfit, and where each width stops working | 4 + header |
| `data/hat-size-by-head-circumference.csv` | Head circumference in inches and cm, converted to US hat sizes | 5 + header |
| `data/scarf-weight-conversion.csv` | Momme, GSM for silk, GSM for wool and cashmere, and what each weight is for | 4 + header |
| `data/scarf-square-size.csv` | Labeled square size, side in cm, diagonal, and how it folds into a band | 3 + header |

## Column notes

**belt-length-by-waist** — `Your waist` is body measurement, not the belt. `Belt length, middle hole` is the length you should order, measured to the middle hole so there are two holes either side to adjust with. `In centimeters` is the same belt length in cm.

**belt-width-by-style** — width bands in inches with the metric equivalent, plus two honest columns: where the width works and where it fights you. Statement widths over 2.25 in are for wearing over a coat, not for belt loops.

**hat-size-by-head-circumference** — US hat size is head circumference in inches divided by π, which is why the numbers look arbitrary (a 22.5-inch head is 7⅛, not 7¼). Multiply a quoted size by 3.14 to recover the measurement.

**scarf-weight-conversion** — the conversion is fixed: 1 momme = 4.340 grams per square meter. A 19 momme silk scarf and an 82 GSM silk scarf are the same cloth.

## Method

- Waist is measured over a shirt, tape snug, at the natural waist. If you wear belts at the hips, measure at the hips and size up.
- Head is measured with a soft tape, starting half an inch above the eyebrows, above the ears, around the widest point at the back. Tape level, snug but not compressing hair.
- Scarf weights come from mill declarations and our own weighings of received stock, not from marketplace copy.

## License

CC BY 4.0. Use them commercially, quote them, remix them — credit "Loui (louishop.com)" and link back to the page you took them from.

## Source pages

- Belts: https://louishop.com/pages/belt-size-width-reference
- Hats: https://louishop.com/pages/hat-size-head-circumference
- Scarves: https://louishop.com/pages/scarf-weight-reference
- Index of all reference tables: https://louishop.com/pages/guides-and-reference-library
- Machine-readable index of the whole data set: https://louishop.com/pages/open-data

## Updates and corrections

Tables are revised when a batch of new width bands or weights lands. If a row looks wrong against your own measurement, say so — corrections go in the next revision. Contact: hello@louishop.com
