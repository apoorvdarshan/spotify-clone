# Spotify Clone

A static recreation of Spotify’s web player built to explore layout and interaction in HTML and CSS. Browse the song cards, like a track, or switch between play and pause. The controls change visually; the page doesn’t stream audio or connect to a Spotify account.

![Spotify web player recreation with a library sidebar, cover art and playback controls](https://github.com/user-attachments/assets/959ef527-f20d-4ca4-81bc-42edb256a344)

## Try it locally

Clone the repository and open `index.html` in your browser. On macOS:

```sh
git clone https://github.com/apoorvdarshan/spotify-clone.git
cd spotify-clone
open index.html
```

No build step or local server is required. Keep the [assets folder](assets/) alongside the page. You’ll need an internet connection for Montserrat from Google Fonts and the Font Awesome icons from cdnjs.

## How the controls work

In [index.html](index.html), each toggle pairs a hidden checkbox with a visible icon inside a label. Clicking the label changes the checkbox state. The `:checked` selectors in [style.css](style.css) handle the rest.

| Try this in the bottom player | What changes |
| --- | --- |
| Click the heart beside “Something About You” | The heart turns red. |
| Click the plus beside the track | A check mark replaces the plus. |
| Click play | The pause icon takes its place. |
| Toggle shuffle or repeat | The selected icon turns green. |

The song cards wrap with Flexbox. Resize the window to see the media queries at work: the search bar collapses to an icon at 804 px, and the right-hand player controls disappear at 776 px.

The only JavaScript is [visits.js](visits.js), which displays a visitor count in the sidebar on HTTPS deployments. It skips local files and localhost.

## Contact

[LinkedIn](https://www.linkedin.com/in/apoorvdarshan/) · [Twitter](https://twitter.com/apoorvdarshan) · [Email](mailto:ad13dtu@gmail.com)
