# Spectrogram Master Challenge

This is a reverse engineering challenge where users download a compiled binary and must analyze it to find the hidden flag.

## Challenge Details

- **Type**: Reverse Engineering
- **Difficulty**: Easy
- **Points**: 50

## Files

- `challenge` - The compiled binary to be reverse engineered
- `flag.txt` - The flag (for verification)
- `Dockerfile` - Builds the container that serves the challenge
- `problem.md` - Challenge description and metadata for cmgr
- `solver/solve.py` - Example solution script

## How It Works

1. The Dockerfile packages the binary and flag into `/challenge/artifacts.tar.gz`
2. cmgr serves this as a downloadable file through the web interface
3. Users download the binary and reverse engineer it
4. The flag is discovered through analysis

## Building and Testing

```bash
cp -r audio-vault/ $CMGR_DIR/

cmgr update


cmgr playtest 18739/audio-vault
```
