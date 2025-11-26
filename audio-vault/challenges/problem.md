# AUDIO VAULT

- Namespace: 18739
- ID: audio-vault
- Type: custom
- Category: Reverse Engineering
- Points: 1
- Templatable: no
- MaxUsers: 0

## Description

Download the binary and analyze it to find the flag.

Download the challenge binary {{url_for("challenge", "here")}}.

## Details
Download the binary from the challenge files:

- `audio_vault`

Make it executable and run it locally:
```bash
chmod +x challenge
./challenge
```
## Hints
- Audacity

## Challenge Options

```yaml
cpus: 0.5
memory: 128m
pidslimit: 20
ulimits:
  - nofile=128:128
diskquota: 64m
init: true
```
## Attributes

- Organization: ACI
- event: 18739-ctf # The name of the CTF event