# Project WAAMP

![logo][1]

* * *

### Preview

![Display][2] | ![Tracklist][3] | ![Tempo][4] | ![Podcast][5]

* * *

### Description

###### W.A.M.M.P. (Windows Audio Modular Media Player, aka WAMMP) project is a pluggable player for windows. It can features a lot of tools for musicians and music listeners as well

Despite there are many music player around, WAMMP project aims to stand out from the pack by following these lines:

*   lightweight
*   extreme modularity
*   flexibility
*   ease of use

### Modularity

![WAMMP audio processing workflow][6]

WAMMP support plugin architecture; installation is very simple, just copy the plugin dll on *plugins* directory and all the required libs on the wammp folder.

With *Tempo* plugin for example, it is possible to slow down music or change the tone is playing on real time.

*Encoder* plugin give the user the possibility of saving all the mixed audio output on the desired format (ex. mp3) and relistening it on any player.

*Example of Encoder plugin saving playing track modified by tempo plugin*

![Encoder plugin][7]

### Podcast

WAMMP can read streamed radio content online. Hold *Shift key* while pressing play button or press "Shift+O" to open url window

![Podcast][5]

### Audio format

Thanks to [BASS][8] audio library, WAMMP supports many audio formats (AAC,AC3,MPC, and so on).
Go to [BASS add-ons page][9], download supported library and place the dll on WAMMP root installation folder.

### Links

*   <https://fstarred.github.io/wammp/>
*   <https://github.com/fstarred/wammp/releases/latest>
*   <http://starredmediasoft.com/audio/wammp/>

 [1]: https://github.com/fstarred/wammp/blob/master/docs/slider_logo.png?raw=true
 [2]: https://github.com/fstarred/wammp/blob/master/docs/display.jpg?raw=true
 [3]: https://github.com/fstarred/wammp/blob/master/docs/tracklist.jpg?raw=true
 [4]: https://github.com/fstarred/wammp/blob/master/docs/tempo_plugin.jpg?raw=true
 [5]: https://github.com/fstarred/wammp/blob/master/docs/podcast.jpg?raw=true
 [6]: https://github.com/fstarred/wammp/blob/master/docs/workflow.png?raw=true
 [7]: https://github.com/fstarred/wammp/blob/master/docs/encoder_plugin.jpg?raw=true
 [8]: http://www.un4seen.com/bass.html
 [9]: http://www.un4seen.com/bass.html#addons