# User Flow

The core product flow is intentionally simple:

1. Upload a photo.
2. Pick a DevFest frame.
3. Download or share the generated avatar.

Frame selection starts the download flow automatically. This keeps the experience quick for event attendees who may be creating an avatar from a phone during a community campaign.

## Initial State

Frame choices are hidden before upload. This keeps users from accidentally generating or downloading placeholder output and helps the interface communicate that the uploaded photo is the primary input.

## Preview

The preview gives users enough crop control to position faces well inside the frame. The cropper should remain comfortable on phones, tablets, laptops, vertical monitors, and wide desktop displays.

## Ready State

After generation, the ready panel presents the final avatar and sharing actions. The share actions should remain secondary to the generated image: users should be able to confirm the result visually before sharing it.

