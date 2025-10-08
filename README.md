# Lite YouTube Playlist

A lightweight YouTube playlist component built on top of [lite-youtube](https://github.com/justinribeiro/lite-youtube/) by Justin Ribeiro.

Standard YouTube embeds are heavy - and all elements are loaded by default. [lite-youtube](https://github.com/justinribeiro/lite-youtube/) solves this for single videos by loading a thumbnail first, then the full player only when clicked.

This component, __lite-youtube-playlist__ extends that concept to playlists, to show multiple videos without the performance hit.

 ![In action](demo/example.png)

## Who It's For

If you're an existing user of `lite-youtube`, or you're looking for a simple, standards-compliant, lightweight embeddable YouTube embeddable playlist, this might be for you.

## Features

- Lightweight: Only loads full player when user clicks
- Responsive: Works on mobile and desktop
- Customizable: Horizontal or vertical thumbnail layouts
- Accessible: Proper semantic HTML
- No dependencies: Just needs lite-youtube

## Under the hood
 - The tool can be embedded via two tags, `<lite-youtube-playlist>`, or alternatively `<video lite-youtube-playlist>`
 - Both tags are interchangeable depending on your requirements. If you need standards compliant or lintable HTML, using the `<video>` tag is recommended.
 - If you prefer more intuitive code `<lite-youtube-playlist>` might make more sense.

## Installation

Include lite-youtube and this component:

```html
<script type="module" src="https://cdn.jsdelivr.net/npm/@justinribeiro/lite-youtube@1/lite-youtube.min.js"></script>
<script type="module" src="https://cdn.jsdelivr.net/gh/quantum-x/lite-youtube-playlist/lite-youtube-playlist.min.js"></script>
```

## Usage

### Basic Playlist

```html
<video lite-youtube-playlist>
  <video playlist-entry 
    videotitle="Video Title"
    videodescription="Video description"
    videoid="VIDEO_ID_HERE">
  </video>
  <video playlist-entry 
    videotitle="Another Video"
    videodescription="Another description"
    videoid="ANOTHER_ID">
  </video>
</video>
```

### Thumbnails with vertical tiled titles

```html
<video lite-youtube-playlist thumb-layout="vertical">
  <!-- video entries -->
</video>
```

### Hide Video Text

```html
<video lite-youtube-playlist video-text="false">
  <!-- video entries -->
</video>
```

### Disable Auto-play on Thumbnail Click

```html
<video lite-youtube-playlist auto-play-thumb="false">
  <!-- video entries -->
</video>
```

## Attributes

### Playlist Attributes

- `thumb-layout`: `"horizontal"` (default) or `"vertical"`
- `video-text`: `"true"` (default) or `"false"` - Show/hide title and description
- `auto-play-thumb`: `"true"` (default) or `"false"` - Auto-play when thumbnail clicked

### Video Entry Attributes

- `videoid`: YouTube video ID (required)
- `videotitle`: Video title (optional, default: "Untitled Video")
- `videodescription`: Video description (optional)
- `videoStartAt`: Start time in seconds (optional, default: "0")
- `params`: Additional YouTube player parameters (optional)
- `posterquality`: Thumbnail quality (optional, default: "hqdefault")

## Backward Compatibility

Old syntax still works:

```html
<lite-youtube-playlist>
  <video-entry videoid="..." videotitle="..."></video-entry>
</lite-youtube-playlist>
```

## Demo

See `demo.html` for working examples.

## Credits

Built on [lite-youtube](https://github.com/justinribeiro/lite-youtube/) by Justin Ribeiro.

## License

MIT
