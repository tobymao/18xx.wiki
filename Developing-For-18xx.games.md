## Getting Started
Set up your development environment using the information in [DEVELOPMENT.md](https://github.com/tobymao/18xx/blob/master/DEVELOPMENT.md)

Source of JSON for new games: [18xx-maker](https://github.com/18xx-maker/games/find/master)

## Architecture of Design
### Backend - `lib/engine/`

### Frontend (UI) - `assets/app/`

## Submitting Edits

## Tips

If getting weird messages after updating code:
Try deleting `public/assets/deps.js` and rerunning

## Troubleshooting

### Docker Make not working getting following error:
`ERROR: Couldn't connect to Docker daemon at http+docker://localhost - is it running?`
1. Try running with `sudo` or adding the user to the docker group (+ logout/-in)
2. Try running `systemctl start docker`