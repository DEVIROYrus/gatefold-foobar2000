# Changelog

All notable changes are listed here. Versions follow [Semantic Versioning](https://semver.org/).

## [Unreleased]

## [2.5.1]

### Added
- Find in the playlist, and type to find in lists.
- TTML lyrics, and translations kept in lyrics files.
- Fonts of your own, from the ones installed.
- A translation button in the Canvas.
- Backup lyrics sources, and lyrics.ovh.
- The queue page shows what plays next.
- Home's now-playing card plays, pauses and skips.

### Changed
- Gatefold opens much faster.

### Fixed
- Various bug fixes.

## [2.5.0]

### Added
- Lyrics translation under each line, with your own AI key.
- Release-type tabs on the artist page, offline too, with compilations.
- Last.fm scrobbling and play counts, with your own API key.
- «Play next» and tidier context menus.

### Fixed
- Various bug fixes.

## [2.4.3]

### Added
- Updates inside Gatefold update the component too.

### Fixed
- Various bug fixes.

## [2.4.2]

### Added
- Playback speed with varispeed and time-stretch modes.
- Dynamic range meter with a DR report.

### Changed
- Big libraries load several times faster.

### Fixed
- Various bug fixes.

## [2.4.1]

### Added
- Playing song highlighted on the album page.
- Pause sign beside a paused song.

### Changed
- Artists and other screens open at once after a start.

### Fixed
- Various bug fixes.

## [2.4.0]

### Added
- Everyone in the library on the Artists page, not only album artists.
- Other spellings of a merged artist on their page.
- Albums the artist appears on, with a count.
- Full release dates.
- Merged artists list in Settings.
- Option to turn autotagging off.
- Choice of order for "Play all".
- Option for a square cover on the album page.

### Changed
- Albums sort by release day.
- Search returns every song of an artist.
- Non-square covers fit a square everywhere.
- Mini player controls scale with the window.

### Fixed
- Various bug fixes.

## [2.3.1]

### Added
- Artists: select several (Ctrl+click) and merge them into one.
- Settings → General → Background tasks: Quiet, Normal, Fast, or only when Gatefold isn't in use.
- Collection check finds albums damaged by earlier autotagging and restores them.

### Changed
- Settings reorganized into Interface, Music and System, with shorter labels.
- Autotagging no longer splits albums, mixes up versions of a song (acoustic, live, remix) or renames artists.
- Faster start with many playlists.

### Fixed
- Various bug fixes.

## [2.3.0]

### Added
- Covers screen: library coverage, pending decisions, weak covers, artist photos and history in one place. Open it from the library toolbar.
- Settings → Your files: what Gatefold writes to your music, and when (#33).
- Autotagging writes Album Artists, Original Year, Script and ASIN, like Picard.

### Changed
- Autotagging re-reads tags from the files before comparing.
- DSD/SACD files are analyzed one at a time, and never while one is playing.

### Fixed
- Various bug fixes.

## [2.2.2]

- Many fixes

## [2.2.1]

- **Columns:** move, resize and hide any column of playlists and album pages, built-in ones too; hide the column titles
- **Output device:** switch it from the Sound button, right-click for a quick menu
- Play counts without extra components
- Disc titles in multi-disc albums, in playlists too
- Cursor follows playback works
- Autotag picks up where the last check stopped
- Faster search on big libraries
- Freezes on big playlists fixed
- Listening history counts every track, the window minimised too
- Plus many smaller fixes

## [2.2.0]

- **Smart shuffle:** Gatefold picks the order itself; Up next shows the real next tracks
- Spectrum analyzer on Now Playing
- The whole track list of an album you have in part; the missing tracks play from YouTube
- Find tags in MusicBrainz for an album or the whole library, with review and undo
- Tag clean-up: junk removed from names and comments
- Power saving on battery
- Animation frame rate setting
- Pick the album's accent from the cover's colours; palette previews when saving
- Performance optimizations
- Tags can be written to the playing track
- Full screen fixes
- Better album colours
- Cover fixes; mixes of the day refreshed daily
- Plus many smaller fixes

## [2.1.0]

- **Equalizer → Headphones:** tuning for your model from 4800+ AutoEq measurements; four styles, strength, kept per output device
- Tracklist tab on Now Playing
- Cover glow in each cover's own colours
- Genres, styles and moods on Now Playing open all their tracks
- A–Z rail and cover size slider in the Library
- Genres: sub-genres and renaming in files
- Tag editor for tracks and albums
- Artist photos: add, drag in, refresh
- Five custom palettes; save an album's palette into any of them
- Album menu everywhere: refresh artwork, foobar2000 Properties
- Animated covers (cover.gif) and romaji under Japanese lyrics
- Recently added without Playback Statistics; duets count for each artist
- Portable foobar2000, touch and pen, full screen on any monitor
- Settings open over the current screen
- Français
- Plus many smaller fixes

## [2.1.0-beta.2] — beta

- Softer cover glow by default; it no longer flickers or disappears
- Settings always open over the current screen
- Palette tab fits without scrolling; no sideways scrollbar on Now Playing
- Picking another lyrics source works
- The genre list left the sidebar

## [2.1.0-beta.1] — beta

- Tracklist tab on Now Playing
- Cover glow in each cover's own colours
- Genres, styles and moods on Now Playing open all their tracks
- A–Z rail and cover size slider in the Library
- Genres: sub-genres and renaming in files
- Tag editor for tracks and albums
- Artist photos: add, drag in, refresh
- Five more custom palettes; save an album's palette into any of them
- Album menu everywhere: refresh artwork, foobar2000 Properties
- Animated covers (cover.gif) and romaji under Japanese lyrics
- Recently added without Playback Statistics; duets count for each artist
- Portable foobar2000, touch and pen, full screen on any monitor
- Français
- Plus many smaller fixes

## [2.0.0] — its own component

- **Gatefold is now its own foobar2000 component, foo_gatefold:** no separate host to install, a faster start and a lighter load. From 1.4 it is one button: the update installs the component, switches foobar2000 to it and brings your likes, history, playlists and settings along.
- **A built-in equalizer:** 10-band graphic or up to 8-band parametric with a draggable curve, presets, A/B and clipping protection, inside foobar2000's DSP chain.
- **Search that forgives:** typos, the wrong keyboard layout, transliteration, initials and missing letters, with suggestions as you type and pictures for every result.
- **Complete discographies** from MusicBrainz, with Deezer and Apple Music as fallbacks, kept on disk for offline use.
- **A light theme** in the spirit of Apple Music, beside the dark one.
- **Seek bar and spectrum styles:** six looks each, from a classic waveform to a live spectrum.
- **Volume levelling** by album, smart or by track, with an EBU R128 target, from the Sound button.
- **Motion:** covers grow into their pages, the menu highlight glides, tracks change with grace (off with the system's «reduce motion»).
- **Picks up where you left off:** the last song waits in the player at the second you stopped.
- **Lighter while playing:** the playing indicator, the spectrum and the breathing cover cost a fraction of what they did, Home opens at once when you come back to it.
- The lyrics button left the screens where lyrics are already shown; T switches lyrics and cover in full screen.
- **A new look, «Islands»:** the menu, the content and the player float over the colour of the playing album; inside, everything stays as calm as before.
- **Home:** continue where you stopped, mood mixes, recently added (or a pick of the day), and «Remember» — a year ago these days, favourites you haven't played for a while.
- **Gatefold's own listening history** (no foo_playcount needed) and **Your year in music**.
- **Artist page:** your most played tracks, the opening of the Wikipedia article, similar artists, and the discography from MusicBrainz marked yours or not.
- **About the album** on Now playing: facts from the tags, credits and label from MusicBrainz, the article's opening.
- **Ctrl+K:** one box for screens, actions, albums, artists and tracks.
- **Library filters:** genre, decade, quality and mood chips for albums and tracks.
- **Smart playlists from your own rules**, no query language; mood playlists refresh once a day.
- **A first-run window** (your music, YouTube, online data, language), a five-item menu, ready-made settings sets, Collection health, «Report a problem».
- **Update channels:** stable, or beta for the brave.
- Playlist covers in the menu, a format badge in the player, an accessibility pass.
- **Interface scale:** «Auto» fits the whole interface to the window — text, covers, gaps and panels grow together on a big screen; or a fixed 90–150 %. The text size of 2.0 is its own, so 1.4 keeps yours after a rollback.
- **Home fills the window edge to edge:** every row has the same number of columns at any size, the rest waits behind «N more»; tabs «All / Albums / Mixes».
- **Settings as one page:** sections on the left inside the island, a short explanation under the settings that need one, choices that never break into lines.
- **Album page:** plays as small bars and DR instead of columns that repeat the same artist and format; on a wide window «In your library» (added, plays, favourite track, dynamics) and more of the artist beside the tracks.
- **Artist page:** «Your most played» uses foo_playcount until Gatefold's own history has enough.
- **Queue with covers:** play now, play next or remove an entry (double click, Enter, Delete).
- **Shuffle and Repeat** as two buttons in the player; a right click opens every playback order and «Stop after current».
- The menu is Home · Now playing · Playlist · Artists · Library (Queue when it has something); Covers left the menu for Settings → Collection health and Ctrl+K. In «By albums» playlists the album column gives way to the header.
- **The whole discography on the artist page:** your albums and the rest from MusicBrainz in one grid (yours by default); a release you do not have opens its track list — your tracks play from the disk, the others through YouTube, with the way back to the album and the artist.
- **An album you have in part** lists the rest of its tracks under yours, playing through YouTube.
- **Smart playlists with several genres at once** (Thrash Metal + Death Metal), exactly these or with their sub-genres; the same for genres heard by the sound analysis.
- **Names:** imported playlists are named after what is in them (Artist — Album), foobar2000's queue playlist stays out of the menu, «Artist featuring X» stays with the artist's album, an album added to the queue keeps its order.
- **Mood mixes** open the same playlist again instead of a second one of the same name, and are never left empty by a refresh.
- MusicBrainz that did not answer is no longer «discography not found» (with «Try again»); album add dates are kept between starts (a faster start on big libraries).
- The interface styles of the fun mode (Toon, 16-bit, Melodic death) are not part of 2.0 for now.

## [1.4.6] — music in archives, fresh mood playlists

- **Music in zip, 7z and rar archives:** foobar2000 plays it without unpacking, and Gatefold now shows it too. The file picker offers archives and opens them like a folder, Library → Folders shows each archive as a folder (marked ZIP / 7Z / RAR), «Show in Explorer» selects the archive, and covers of such albums are kept in Gatefold, since nothing can be written into an archive.
- **Mood playlists are different every time:** «Energetic», «Calm» and the others pick from every track that fits (the best ones likelier) and keep the last picks aside, so new playlists go round the whole library instead of the same top 50; one artist never plays twice in a row.

## [1.4.5] — appears on, own separators, selectable album tracks

- **Appears on:** an artist page also lists the albums where the artist only sings a song or two (a guest, a compilation); artists with no album of their own get a page too, and a tile in Artists if you turn it on in Settings → Library (#10).
- **Your own artist separators** («x», «vs.», «+»…) next to the built-in ones in Settings → Library (#10).
- **Tracks on an album page can be selected:** click, Shift/Ctrl+click, Ctrl+A; the context menu acts on all of them (#10).

## [1.4.4] — removable artist photos, full separators preview

- **«Remove photo»** on an artist (page and menu): a wrong picture goes away and is not looked for again; «Find photo again» brings it back (#10).
- **Separators preview lists every name:** a filter and «Show more» instead of a cut at 80, so any name can be kept whole (#10).
- **A playlist file dropped on «New playlist»** gives the playlist its name (#10).

## [1.4.3] — network folders, sharper covers, honest Up next

- **«Open folder…» plays the folder's tracks** (subfolders and network shares too) instead of failing with «Unsupported file format» (#7).
- Added tracks start playing from the first new one; a folder without music leaves no empty playlist.
- Covers removed from a network share are kept in the profile first (a share has no Recycle Bin).
- Albums subtitle is right again after switching Library modes.
- **Sharper covers:** Now Playing and the Canvas ask foobar2000 for a cover as big as your screen shows it (it was stretched on big and high-DPI screens).
- **Up next shows what really plays next:** the queue first, then the playlist order, wrapping round with «repeat playlist», the rest of the album with «shuffle albums». With «shuffle tracks» foobar2000 picks the next track only when it is time, so instead of the playlist order the panel says so.
- **A stretched download is no longer taken for a big cover:** when a source serves a small picture blown up to 1000–3000 px, a sharper copy from another source wins, and «Improve covers» no longer replaces a cover with a blown-up one.

## [1.4.2] — every song in one list

- **Library → Tracks:** every song in one list — sort by artist, title, album, year, genre, length or play statistics, filter as you type, a letter index, Shift/Ctrl selection; a double click plays the list from that song (a big list starts at once and fills in the background).
- **Canvas no longer opens by itself while you work in another program:** only idle time in foobar2000's own window counts.
- **No more clipped letters:** descenders and accents of big titles (Now Playing, playlist name) keep their room.
- **The library is read once** for the album grid, Tracks and Folders instead of up to three times.

## [1.4.1] — big libraries, folders, sharper text

- **Library → Folders:** browse the library by its folders — play, shuffle, queue or send a whole folder, filter everything below it, show an album's folder; optionally files not yet in the library.
- **Sharper text (ClearType) everywhere except Now Playing:** the background stands still there instead of drifting under the text.
- **Big libraries: no more «Not responding».** Background work never makes foobar2000 wait: no blocking PowerShell fallbacks, downloads stay asynchronous, the cover sweep no longer rewrites tracks (covers for shared folders are kept in Gatefold), and background work pauses while foobar2000 imports files.

## [1.4.0] — your covers, editions, several artists, your colours, sound

**Covers your way.** «Cover…» on an album page (and in an album's menu, and on Now Playing) opens one sheet for the picture and where it goes.

- **The picture:** a file from your computer, one dropped on the sheet or pasted (Ctrl+V), the images in the album's folder and in its tags (front, back, disc), or the web (iTunes, Deezer, MusicBrainz) — each with its real size.
- **Where it goes, asked every time** (your last answer comes first): **only in Gatefold** — kept in Gatefold's own database, music files and folders untouched; **into the tracks' tags**; or **a file next to the tracks** under the name you give it.
- **A cover you chose is yours:** Gatefold never searches for it or replaces it again, the quality check leaves it alone, and «Remove my cover» forgets it without touching any file.
- **Covers kept elsewhere by a rule:** Settings → Covers → «Your covers» takes a path in title formatting (`D:\Covers\%album artist% - %album%`, the extension is found by itself), previews it on the playing album and applies it to the whole library.
- **Covers found online** for an album without one go where Settings → Covers says — now also «only in Gatefold»; an album that has a cover gets another one only when you pick it.
- **Not every cover is square:** an LP sleeve or a CD booklet is shown whole — on square tiles over a blurred copy of itself, on the album page and Now Playing in its own proportions — and no longer counts as a defect.

**Editions are albums of their own.** foobar2000 groups an album by title and album artist, so a 2014 album and its 2016 reissue with remixes played as one album with every song twice. Now an album whose tracks lie in different release folders (CD1/CD2 sub-folders still belong together), or carry different years in one folder, is split into editions — unless the parts are only the discs of one release or share a MusicBrainz release id. Each edition has its own tile, tracks, cover and colours, is named by its edition tag (`%edition%`, `%version%`, `%releasecomment%`), what its folder name adds, or its year («2016 · Deluxe»), and its page links the «Other editions». A track opens the edition it is on. Settings → Library can turn it off.

**Several artists in one name.** «Alpha; Beta» — or a multi-value «album artist» tag — is two artists: the album is listed under each in Artists, its page links each name, and playlist rows and the player bar link every artist to its own page. «;» and multi-value tags are split by default; «/», «,», «&» and «feat.» can be added in Settings → Library, with a preview of every name in your library they would split and a tick to keep a name whole (AC/DC, Simon & Garfunkel).

**Your colours.** «Colours…» on an album page: pick the accent from the cover's own colours or any colour, and the background tint if you like; the album shows them on its page and the whole interface takes them while it plays. **«Custom»** joins the fixed themes in Settings → Look: your background and two accents, with export and import as a small file. Whatever you pick, text keeps its contrast, and an accent that would vanish on the background is moved just enough to be seen — the sheet says when.

**Sound.** A new button in the player bar opens your DSP presets (Headphones, Speakers, Night…) for one-click switching, shows the chain playing now (lit while one is active), and opens foobar2000's own equalizer and DSP Manager. An equalizer drawn in the theme needs the component to expose DSP settings; the request is written up in `docs/upstream/dsp-config-request.md`.

**The radio keeps to the seed's music.** Real radios still let in about one stranger in five (anime and K-pop songs, prog bands, the same famous names on every radio), and played the seed's artist and single albums too often. Now:

- **Your playlists count only a little**, and only when an artist sits next to the seed in two playlists or more; playlists of favourites from everywhere (over 120 artists) do not count at all. One mixed playlist used to make everything in it «related».
- **The genres have the last word:** an artist the services relate but whose MusicBrainz genres contradict the seed's comes on only when Deezer and ListenBrainz both point to it, and then rarely. The genres of the leading candidates are fetched first, and the radio is scored again as they arrive.
- **Artists that turn up on every radio whatever the seed** (remembered over your last radios) are held back unless the genres agree.
- **The famous count less as evidence:** related-of-related lists and co-listening favour the big names (Iron Maiden turns up next to almost anybody), so their weight shrinks with how much more famous an artist is than the seed (Deezer's fan counts), and they no longer count as a second, independent source that could override the genres. Only Deezer's own related list and ListenBrainz do.
- An artist Deezer names directly as related is never held back as a «hub» (Bumblefoot on a Freak Kitchen radio).
- **More variety:** one song per album (the seed's own album included), at most two songs of an artist in 25 (three in a small library), the seed's artist about every eighth track. Release years count only while the genres are unknown (a retro band of the 2010s is an 80s band).

## [1.3.0] — your own columns, a much more accurate radio, YouTube subtitles

**YouTube subtitles: a button to switch them.** YouTube turned captions on by itself for many videos (an owner's default, a language other than yours), and there was no way to hide them. Now the CC button in the player switches them on and off (or the C key), and the choice is kept for every following video — off by default.

- **The arrow next to it lists the video's tracks**, YouTube's generated ones marked as such, the current one ticked. The language you pick is remembered and chosen first on later videos; otherwise the interface language, then YouTube's own pick.
- **Auto-translate** into the interface language (YouTube's translation) when a video has no track in it, and **four subtitle sizes**.
- The button shows the language on a small tag, says when a video has no subtitles at all, and is part of the fullscreen controls. The player itself now speaks the interface language (track names, YouTube's own labels).

**Every tooltip in the interface language.** Since 1.1.0 the language file loads in the background, and the module that turns `title` into the theme's own tooltips could run first and keep the Russian text: the play button said «Воспроизведение / пауза (Пробел)» in an English interface, and so did many other buttons, in the main window and in the mini player. The tooltips now wait for the language, and the tests read every tooltip on every screen, with the language file arriving late on purpose.

**Your own columns.** Any tag or title formatting pattern becomes a column of the playlist view, of the album page, or both — like Default UI's custom columns: `%performer%`, `%genre%`, `$if2(%label%,%publisher%)`, your own fields. Settings → Playlists → Columns: fifteen ready-made ones (year, composer, rating as stars, plays, last played, date added, BPM, label…) or your own pattern, with a live preview on the playing track and a clear message when foobar2000 cannot read a pattern (the other columns keep working). Each column has its width and alignment (numbers go to the right by themselves). A right click on a list's header (or its ⋯ button) switches columns on and off for that list. Values come from foobar2000 a page at a time, so a huge playlist costs nothing until it is scrolled; in a narrow window the columns step aside.

**Playlists link to the music.** The artist and the album of every row are links, in every view, and so are the album headers. The song's title opens its album with the song marked (a double click still plays it).

**A much more accurate radio.** «Radio» on Now Playing could start from the wrong song: the button kept the track that was playing when the cover last changed, so within one album it was always the first song played. And the radio let the neural sound analysis bring in artists on its own — a K-pop or J-rock song mixed like a Finnish rock song came on — and filled 25 tracks at any cost. Now:

- **The radio is the track's**: it starts from the song playing when you press the button, is named after it («Radio: Still Standing — The Rasmus») and is steered by its sound.
- **Who comes on is decided by people first:** Deezer's related artists (and the ones several of them agree on), **ListenBrainz** (artists listened to in the same sessions), and **your own playlists** — each can only add, and sources that agree count more. Then by the content: **MusicBrainz genres** of every artist (rare shared genres weigh most), the sound as a **percentile of your library**, and the **Discogs styles** the network hears, compared as distributions. An artist only the sound points to must match on everything, and never against the genre.
- **What is played of an artist:** the song closest in sound to the seed, weighed with how well known it is (the artist's top tracks on Deezer) and how often you play it. A track is only chosen once it has been listened to. **Remixes, live versions, demos, karaoke, intros and interludes stay out** (unless the seed is one), and the same song on another album does not come twice.
- **Order:** the first tracks come from the closest artists, then the circle widens; the seed's artist returns about every sixth track; at most three tracks of an artist in 25; artists whose songs keep sounding off, or that you skip, fade out — and so does music that sounds like what you skipped. When nothing fitting is left, the radio says so and stops instead of playing anything.
- **«Why is this track on the radio?»** in a radio track's menu names the reasons.
- Answers from the services are kept for two weeks, so a radio of the same artist starts at once.

**Escape closes an open menu in the YouTube view** instead of also leaving the view.

## [1.2.0] — volume levelling, album details

**Volume levelling** — Settings → Volume levelling: one switch, and every album plays as loud as the next while keeping its own quiet and loud moments. A quiet interlude stays quiet: by default the gain is the album's, measured over the whole album at once, never the track's own.

- **How it levels:** by album (default), «smart» (by album when an album plays in order, by track in shuffle) or each track.
- **Target loudness:** −18 LUFS (ReplayGain 2.0 standard), −16 (like Apple Music), −14 (like Spotify and YouTube) or −23 (like radio and TV). Above −18 the preamp adds gain, and clipping prevention keeps very dynamic albums below the target rather than distorting them.
- **The levelling is foobar2000's own ReplayGain:** sample-exact, gapless, with clipping prevention by the stored peaks. Gatefold sets it up, and puts foobar2000's previous ReplayGain settings back when levelling is turned off.
- **Tracks without ReplayGain values are measured in the background**, the way the ReplayGain 2.0 scanner measures them: EBU R128 / ITU-R BS.1770-4 loudness with both gates, true peak by 4× oversampling, mono as dual mono, LFE left out. It runs in a worker, gives way to what you are doing and pauses on battery. The standard REPLAYGAIN_* tags are written and read back to check them; the audio is never touched.
- **Albums are found the careful way:** album tag + album folder (CD1 / Disc 2 sub-folders belong to one album), one title by two album artists in one folder stays two albums, and a compilation stays one.
- **An album missing an album gain on any of its tracks is measured again as a whole.** Otherwise foobar2000 would fall back to that track's own gain, and the interlude would jump up.
- **The album you are listening to comes first:** its playing track is measured before anything else and its tags are written at once, so the following tracks play levelled; when playback moves to another album that is still waiting, that album jumps to the front of the queue. Nothing is written in the last seconds before a track change.
- **Opus files** get R128_TRACK_GAIN / R128_ALBUM_GAIN (their own standard, RFC 7845) next to the REPLAYGAIN_* fields. The status line counts only the albums that still lack values and names any format whose files do not keep them.
- **Fast:** several tracks are measured side by side in workers while foobar2000's decoder is kept busy without a break (about as fast as foobar2000 can decode). Only while you are using the computer does it slow down to one track at a time.

**Album details, on request.** An album page stays as it was until you ask for more: the «Details» button, a click on the track count, or the I key (remembered). Then:

- **A card** fills the empty right side of the header with what the album actually has: format (FLAC 24/96), bitrate, size, loudness (LUFS, from ReplayGain), dynamic range (foo_dr_meter), plays and the last one, date added (foo_playcount), release date, label and catalogue number, genres, discs, and the folder (a click opens it).
- **The track list gains columns:** format, bitrate, loudness, DR and plays — only the ones this album has values for, and without the artist column when every track is by the album artist.
- **It fits any window:** the card narrows to two columns, then becomes one line under a smaller cover, so the track list always keeps its room.

**VU meters read what you hear.** The live stream comes before ReplayGain, so the meters now apply the gain foobar2000 applies to the playing track (the same rules: source, preamp, clipping prevention). A new default for 0 VU, «Auto», measures the level of the album that is playing from the very signal the meter shows (a gated running mean: quick to follow a louder stretch, slow to follow a quieter one), so the needle swings around −6 VU and reaches the red only on the loudest moments — on a loud modern master and a quiet old record alike, with or without tags. Hover the meter to see what 0 VU stands for right now. The fixed −18 / −14 / −10 dBFS references are still there.

## [1.1.1] — hotfix

**Synced lyrics no longer run ahead of the song.** The position came from the component's once-a-second time event, which is meant for a clock display: whole seconds, no timestamp, and it can run ahead of what you hear. Lyrics, the seek bar, the Canvas, the mini player and the seekbar panel now follow the ~10 Hz latency-compensated position (`playback:timeHighRes`, with its timestamp), ignore the stale sample that can follow a seek, and catch up at once when the window is shown again.

**Genre names keep their abbreviations** — AOR, EDM, IDM, R&B, UK Garage, NWOBHM instead of «Aor», «Edm», «R&b».

**YouTube search in Chinese** asks for results in Simplified Chinese (the API wants `zh-Hans`).

## [1.1.0] — VU meters, similar albums, three more languages

**VU meters** — two needle meters (left and right channel) instead of the spectrum on Now playing, and in the Canvas. Off by default: Settings → Appearance → VU meters. They measure the RMS of each channel of what foobar2000 plays and move like real VU meters (IEC 60268-17: 300 ms, a little overshoot); classic ivory dials or the album's colours; 0 VU at −18, −14 or −10 dBFS. Two meters side by side, or one dial with both needles.

**Similar albums** — with sound analysis on, an album page ends with albums by other artists in your library that sound alike.

**Sound analysis offer** — once the library has ten albums or more, Gatefold offers once, quietly, to turn sound analysis on; «Not now» means it doesn't ask again.

**German, Spanish and Chinese (Simplified)** — the interface (picked from Windows or in Settings) and, for German and Spanish, the installer.

## [1.0.0] — first public release

Gatefold turns foobar2000 (2.x, 64-bit) into a full-window player whose colours come from the cover of the playing album.

**Install** — one installer sets up foobar2000, the component, the runtime it needs and the theme, adds Gatefold shortcuts and makes Gatefold foobar2000's interface: foobar2000 opens straight in Gatefold (the previous configuration is backed up). Updates come later in one click, checksum-verified, with «Restore previous version».

**Looks** — album-driven colour (or fixed Dark / Light / Grey), text size 13–20 px, animations at the monitor's refresh rate; Now playing with a breathing cover, spectrum, format badges and synced lyrics; full-screen Canvas, also on a second monitor; a mini player; taskbar buttons, progress and an optional tray icon.

**Music** — playlists in four views with real editing (multi-select, drag, Delete, undo); Liked; library, artists and album pages; the colour wall (the library by cover colour, twelve named colours); smart playlists without the query language, with a live count and example tracks; «More like this» radio from your own library; cover art search and quality checks.

**Sound analysis (optional, on your computer)** — a neural network listens to each track once; then radio and «Similar tracks» go by sound, smart playlists gain moods (calm, energetic, sad, happy, party, instrumental, acoustic) and genres by sound, and Now playing shows the track's genres (MusicBrainz, ordered by sound) and mood.

**Also** — YouTube (links, or search with your own API key), foobar2000's own menus and settings inside the theme, English and Russian. No telemetry; every network request belongs to a feature (see Privacy in the README). Unofficial lyrics sources and the key-less YouTube search are off by default.
