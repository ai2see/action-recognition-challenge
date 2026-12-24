# Action Recognition Challenge

You have 40 short videos of people exercising, in four categories. Build something that takes a video and predicts which action it shows.

How would you approach it, and what is the best model you can build with this little data?

## Data

```
dataset/
├── jumping_jack/
│   ├── train/   7 videos
│   └── test/    3 videos
├── jump_rope/   (same layout)
├── lunge/       (same layout)
└── squat/       (same layout)
```

The folder name is the label.

## What to produce

1. Code that trains or builds your classifier.
2. A way to run it on a single new video and get a predicted label.
3. Results on the test videos, and your view of how far to trust them.

A simple approach that works and that you can explain beats a complex one that is half finished.

## Rules

- You have about 45 minutes. Think out loud as you go.
- Use any language, library or AI tool you like, including Claude Code. You should be able to explain every choice in the final solution.
- Pretrained models are fine. Please don't download more clips from the source dataset.
- Ask questions at any point.

## Data source

Clips are trimmed and re-encoded from [UCF101](https://www.crcv.ucf.edu/data/UCF101.php): K. Soomro, A. R. Zamir and M. Shah, *UCF101: A Dataset of 101 Human Actions Classes From Videos in The Wild*, CRCV-TR-12-01, 2012.
