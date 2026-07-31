# User Flow

The core product flow is intentionally simple:

1. Upload a photo.
2. Pick a DevFest frame.
3. Download or share the generated avatar.

Frame selection generates the merged avatar preview and smoothly scrolls the viewport to focus on the Ready panel. Users can inspect the generated avatar and choose when to download or share.

## Initial State

Frame choices are hidden before upload. This keeps users from accidentally generating or downloading placeholder output and helps the interface communicate that the uploaded photo is the primary input.

## Preview

The preview gives users enough crop control to position faces well inside the frame. The cropper should remain comfortable on phones, tablets, laptops, vertical monitors, and wide desktop displays.

## Ready State

After generation, the ready panel presents the final avatar preview and action buttons. The Download button is highlighted as the primary action (styled in Google Blue for dark mode and pastel blue for light mode), while social sharing and caption copying buttons provide secondary actions. The viewport automatically scrolls to focus on the ready panel so mobile users see the result immediately without manual scrolling.

