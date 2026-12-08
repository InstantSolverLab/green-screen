# Green Screen

Remove a green or blue backdrop from a video and put a picture, another video or a solid colour behind it. Everything runs in your web browser, so your footage is never uploaded. It's free and needs no account.

**▶ Use it now: [instantsolverlab.github.io/green-screen](https://instantsolverlab.github.io/green-screen/)**

There's nothing to install. Open the link, choose your video, and save the result as a new video file.

---

## Features

- **Automatic backdrop detection.** The app finds the green (or blue) colour as soon as you open a video and sets the removal strength to suit it.
- **Live preview.** You see the result as you adjust it, with three views:
  - **Result:** the finished picture.
  - **Cut-out check:** a black-and-white mask. The backdrop should be pure black and the person pure white.
  - **Original:** the untouched footage.
- **Fine-tuning:** "How much to remove", "Edge softness" and "Green glow removal" sliders.
- **Pick from video:** click the backdrop in the picture to set its colour by hand.
- **Trim the edges:** hide light stands, walls or anything else beside the backdrop.
- **Positioning:** drag the picture to move the person, scroll to resize, or use the sliders.
- **Background choices:** a solid colour, a picture or another video. A video background loops behind the person.
- **Output sizes:**
  - Same as the background
  - Same as the green-screen video
  - 1920 × 1080
  - 1280 × 720
  - 1080 × 1920 (vertical)
  - 1080 × 1080 (square)
  - 3840 × 2160 (4K)
- **Sound:** from the green-screen video, from the background video, or none.
- **Quality:** High, Standard or Smaller file.
- **Saves as MP4 (H.264).** If your browser can't make MP4, it saves WebM instead.

## How to use it

1. Open the app and click **Open the green-screen video**. You can also drag a video onto the page. MP4 and WebM both work.
2. Under **Background**, choose **Colour** or **Picture or video**.
3. Check the edges. If they aren't clean, switch to **Cut-out check**:
   - Grey specks in the black: raise **How much to remove** a little.
   - Grey patches on the person: lower it.
   - A green tint on skin or hair: raise **Green glow removal**.
4. Drag and scroll on the preview to place the person.
5. Under **Save**, choose a video size, sound and quality, then click **Save video**.

The video plays through once while it's being made, so keep the tab open and in front until it finishes. The new file goes to your downloads folder.

Keyboard: press **Space** to play or pause the preview.

## Filming tips

- **Light the backdrop evenly**, with no wrinkles or shadows.
- **Stand a metre or two in front of the backdrop**, so green light doesn't reflect onto you.
- **Don't wear green**, or that part of you will disappear too. On a blue screen, avoid blue clothes such as denim.

## Privacy and offline use

The app is a single self-contained HTML file. It has no server, no analytics and no tracking, and it makes no network requests. Videos and pictures are opened from your own device and processed there. The page's Content Security Policy blocks outside connections altogether.

To use it with no internet connection at all, save the page while it's open (**Ctrl + S**, or **⌘ + S** on a Mac). Later, open the saved file in your browser.

## Browser support

The app uses WebGL to remove the backdrop and the WebCodecs API to make the video. It works best in a current version of **Chrome** or **Edge**. Browsers without WebCodecs fall back to recording the preview in real time, which usually produces a WebM file. If a browser can't make videos at all, the app says so.

## How the removal works

Each pixel is compared with the backdrop colour by its colour (chroma) alone. Brightness is ignored, so shadows and uneven light on the backdrop are still removed.

- **Removal strength:** after the backdrop colour is detected or picked, "How much to remove" is set to half the distance between the backdrop colour and grey. "Edge softness" is set to 0.4 times that distance. This removes the backdrop's own colour variation while keeping skin, hair and black, white or grey clothing.
- **Why it adapts:** a dim fabric backdrop needs a much lower setting than a bright studio green.
- **Green glow removal:** this takes the green tint out of edge pixels by fading them toward grey.

## Credits

- Video files are assembled with [mp4-muxer](https://github.com/Vanilagy/mp4-muxer) and [webm-muxer](https://github.com/Vanilagy/webm-muxer) by Vanilagy (MIT License). Both are included in the page.

## License

MIT
