
VLG Pixel Play'27
# PixelPlay'27: Satellite Image Restoration

## Problem
Restore corrupted 128x128 satellite tiles. 
Score: 0.6 x FSIMc + 0.4 x MS-SSIM.

## Approach
(1 paragraph: U-Net that predicts a correction added to the input.)

## Experiments
(table: what changed, why, local score, leaderboard score)

## Key findings
- Test inputs were hazier than training inputs (brightness 121 vs 104), so we added synthetic haze and stripes during training.
- Outputs were too smooth (sharpness 58 vs 133), which motivated an edge-aware loss.

## How to run
(which notebook, what order)
