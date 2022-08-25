# Usage

## $ lb -h

```shell
xk media library

local media subcommands:
  fsadd [extract, xr]                Create a local media database; Add folders
  subtitle [sub]                     Find subtitles for local media
  listen [lt]                        Listen to local media
  watch [wt]                         Watch local media
  filesystem [fs]                    Browse files

online media subcommands:
  tubeadd [ta]                       Create a tube database; Add playlists
  tubeupdate [tu]                    Update your saved playlists
  tubelist [playlist, playlists]     List added playlists
  tubewatch [tw, tube, entries]      Watch the tube
  tubelisten [tl]                    Listen to the tube

browser tab subcommands:
  tabsadd                            Create a tabs database; Add URLs
  tabs [tabswatch, tb]               Open your tabs for the day
```

## $ lb fsadd -h

```shell
usage: lb fsadd [--audio | --video | --filesystem] [database] paths ...

    The default database type is video:
        lb fsadd ./tv/
        lb fsadd --video ./tv/  # equivalent

    This will create audio.db in the current directory:
        lb fsadd --audio ./music/

    The database location must be specified to reference more than one path:
        lb fsadd --audio podcasts.db ./podcasts/ ./another/folder/

positional arguments:
  database
  paths

options:
  -h, --help     show this help message and exit
  --audio        Create audio database
  --filesystem   Create filesystem database
  --video        Create video database
  --verbose, -v
```

## $ lb subtitle -h

```shell
usage: lb subtitle [-h] [--youtube-only] [--subliminal-only] [--verbose]
                   [paths ...]

positional arguments:
  paths

options:
  -h, --help         show this help message and exit
  --youtube-only
  --subliminal-only
  --verbose, -v
```

## $ lb listen -h

```shell
usage: lb listen [database] [optional args]

    Control playback:

        To stop playback press Ctrl-C in either the terminal or mpv

        Create global shortcuts in your desktop environment by sending commands to mpv_socket:

        echo 'playlist-next force' | socat - /tmp/mpv_socket

    If not specified, listen will try to read audio.db in the working directory:

        lb listen
        lb listen ./my/other/database/is-a/db.db

    Override the default player (mpv):

        lb does a lot of things to try to automatically use your preferred media player
        but if it doesn't guess right you can make it explicit:

        lb listen --player "vlc --vlc-opts"

    Cast to chromecast groups:

        lb listen --cast --cast-to "Office pair"
        lb listen -ct "Office pair"  # equivalent

        If you don't know the exact name of your chromecast group run `catt scan`

    Print instead of play:

        Generally speaking, you should always be able to add `-p` to check what the play queue will look like before playing--even while using many other option simultaneously.
        The only exceptions that I can think of are `-OO` and `-OOO`. In those cases the results might lie.

        lb listen --print --limit 10  # print the next 10 files
        lb listen -p -L 10  # print the next 10 files
        lb listen -p  # be cautious about running -p on an unfiltered set because this will print _all_ the media

        Printing modes

        lb listen -p    # print in a table
        lb listen -p p  # equivalent
        lb listen -p a  # print an aggregate report
        lb listen -p f  # print fields -- useful for piping paths to utilities like xargs or GNU Parallel

        Check if you've downloaded something before

        lb listen -u duration -p -s 'title'

        Print an aggregate report of deleted media

        lb listen -w is_deleted=1 -p a
        ╒═══════════╤══════════════╤═════════╤═════════╕
        │ path      │ duration     │ size    │   count │
        ╞═══════════╪══════════════╪═════════╪═════════╡
        │ Aggregate │ 14 days, 23  │ 50.6 GB │   29058 │
        │           │ hours and 42 │         │         │
        │           │ minutes      │         │         │
        ╘═══════════╧══════════════╧═════════╧═════════╛
        Total duration: 14 days, 23 hours and 42 minutes

        Print an aggregate report of media that has no duration information (likely corrupt media)

        lb listen -w 'duration is null' -p a

        Print a list of videos which have below 1280px resolution

        lb wt -w 'width<1280' -p f

        View how much time you have listened to music

        lb lt -w play_count'>'0 -p a

        See how much video you have

        lb wt video.db -p a
        ╒═══════════╤═════════╤═════════╤═════════╕
        │ path      │   hours │ size    │   count │
        ╞═══════════╪═════════╪═════════╪═════════╡
        │ Aggregate │  145769 │ 37.6 TB │  439939 │
        ╘═══════════╧═════════╧═════════╧═════════╛
        Total duration: 16 years, 7 months, 19 days, 17 hours and 25 minutes

        View all the columns

        lb listen -p -L 1 --cols '*'

        Open ipython with all of your media

        lb listen -vv -p --cols '*'
        ipdb> len(db_resp)
        462219

    Set the play queue size:

        By default the play queue is 120. Long enough that you probably haven't noticed but short enough that the program is snappy.

        If you want everything in your play queue you can use the aid of infinity.

        Pick your poison (these all do effectively the same thing):
        lb listen -L inf
        lb listen -l inf
        lb listen --queue inf
        lb listen -L 99999999999999999999999

        You might also want to restrict the play queue when you only want 1000 random files for example:

        lb listen -u random -L 1000

    Offset the play queue:

        You can also offset the queue. For example if you want to skip one or ten media:

        lb listen -S 10  # offset ten from the top of an ordered query

    Repeat

        lt                  # listen to 120 random songs (DEFAULT_PLAY_QUEUE)
        lt --limit 5        # listen to FIVE songs
        lt -l inf -u random # listen to random songs indefinitely
        lt -s infinite      # listen to songs from the band infinite

    Constrain media by search:

        Audio files have many tags to readily search through so metadata like artist, album, and even mood are included in search.
        Video files have less consistent metadata and so only paths are included in search.

        lb listen --include happy  # only matches will be included
        lb listen -s happy         # equivalent

        lb listen --exclude sad   # matches will be excluded
        lb listen -E sad          # equivalent

        Double spaces are parsed as one space

        -s '  ost'        # will match OST and not ghost
        -s toy story      # will match '/folder/toy/something/story.mp3'
        -s 'toy  story'    # will match more strictly '/folder/toy story.mp3'

    Constrain media by arbitrary SQL expressions:

        lb listen --where audio_count = 2  # media which have two audio tracks
        lb listen -w "language = 'eng'"    # media which have an English language tag (this could be audio or subtitle)
        lb listen -w subtitle_count=0      # media that doesn't have subtitles

    Constrain media to duration (in minutes):

        lb listen --duration 20

        lb listen -d 6  # 6 mins ±10 percent (ie. between 5 and 7 mins)
        lb listen -d-6  # less than 6 mins
        lb listen -d+6  # more than 6 mins

        Can be specified multiple times:

        lb listen -d+5 -d-7  # should be similar to -d 6

        If you want exact time use `where`

        lb listen --where 'duration=6*60'

    Constrain media to file size (in megabytes):

        lb listen --size 20

        lb listen -z 6  # 6 MB ±10 percent (ie. between 5 and 7 MB)
        lb listen -z-6  # less than 6 MB
        lb listen -z+6  # more than 6 MB

    Constrain media by throughput:

        Bitrate information is not explicitly saved but you can use file size and duration as a proxy:

        wt -w 'size/duration<50000'

    Constrain media to portrait orientation video:

        lb listen --portrait
        lb listen -w 'width<height' # equivalent

    Specify media play order:

        lb listen --sort duration   # play shortest media first
        lb listen -u duration desc  # play longest media first

        You can use multiple SQL ORDER BY expressions

        lb listen -u subtitle_count > 0 desc # play media that has at least one subtitle first

    Play media in order (similarly named episodes):

        lb listen --play-in-order

        There are multiple strictness levels of --play-in-order.
        If things aren't playing in order try adding more `O`s:

        lb listen -O    # normal
        lb listen -OO   # slower, more complex algorithm
        lb listen -OOO  # strict

    Post-actions -- choose what to do after playing:

        lb listen --post-action delete  # delete file after playing
        lb listen -k ask  # ask after each whether to keep or delete
        lb listen -k askkeep  # ask after each whether to move to a keep folder or delete

        The default location of the keep folder is ./keep/ relative to each individual media file
        You can change this by explicitly setting an absolute `keep-dir` path:

        lb listen -k askkeep --keep-dir /home/my/music/keep/

    Experimental options:

        Duration to play (in seconds) while changing the channel

        lb listen --interdimensional-cable 40
        lb listen -4dtv 40

positional arguments:
  database       Database file. If not specified a generic name will be used:
                 audio.db, video.db, fs.db, etc

options:
  -h, --help     show this help message and exit
  --verbose, -v
```

## $ lb watch -h

```shell
usage: lb watch [database] [optional args]

    Control playback:

        To stop playback press Ctrl-C in either the terminal or mpv

        Create global shortcuts in your desktop environment by sending commands to mpv_socket:

        echo 'playlist-next force' | socat - /tmp/mpv_socket

    If not specified, watch will try to read video.db in the working directory:

        lb watch
        lb watch ./my/other/database/is-a/db.db

    Override the default player (mpv):

        lb does a lot of things to try to automatically use your preferred media player
        but if it doesn't guess right you can make it explicit:

        lb watch --player "vlc --vlc-opts"

    Cast to chromecast groups:

        lb watch --cast --cast-to "Office pair"
        lb watch -ct "Office pair"  # equivalent

        If you don't know the exact name of your chromecast group run `catt scan`

    Print instead of play:

        Generally speaking, you should always be able to add `-p` to check what the play queue will look like before playing--even while using many other option simultaneously.
        The only exceptions that I can think of are `-OO` and `-OOO`. In those cases the results might lie.

        lb watch --print --limit 10  # print the next 10 files
        lb watch -p -L 10  # print the next 10 files
        lb watch -p  # be cautious about running -p on an unfiltered set because this will print _all_ the media

        Printing modes

        lb watch -p    # print in a table
        lb watch -p p  # equivalent
        lb watch -p a  # print an aggregate report
        lb watch -p f  # print fields -- useful for piping paths to utilities like xargs or GNU Parallel

        Check if you've downloaded something before

        lb watch -u duration -p -s 'title'

        Print an aggregate report of deleted media

        lb watch -w is_deleted=1 -p a
        ╒═══════════╤══════════════╤═════════╤═════════╕
        │ path      │ duration     │ size    │   count │
        ╞═══════════╪══════════════╪═════════╪═════════╡
        │ Aggregate │ 14 days, 23  │ 50.6 GB │   29058 │
        │           │ hours and 42 │         │         │
        │           │ minutes      │         │         │
        ╘═══════════╧══════════════╧═════════╧═════════╛
        Total duration: 14 days, 23 hours and 42 minutes

        Print an aggregate report of media that has no duration information (likely corrupt media)

        lb watch -w 'duration is null' -p a

        Print a list of videos which have below 1280px resolution

        lb wt -w 'width<1280' -p f

        View how much time you have listened to music

        lb lt -w play_count'>'0 -p a

        See how much video you have

        lb wt video.db -p a
        ╒═══════════╤═════════╤═════════╤═════════╕
        │ path      │   hours │ size    │   count │
        ╞═══════════╪═════════╪═════════╪═════════╡
        │ Aggregate │  145769 │ 37.6 TB │  439939 │
        ╘═══════════╧═════════╧═════════╧═════════╛
        Total duration: 16 years, 7 months, 19 days, 17 hours and 25 minutes

        View all the columns

        lb watch -p -L 1 --cols '*'

        Open ipython with all of your media

        lb watch -vv -p --cols '*'
        ipdb> len(db_resp)
        462219

    Set the play queue size:

        By default the play queue is 120. Long enough that you probably haven't noticed but short enough that the program is snappy.

        If you want everything in your play queue you can use the aid of infinity.

        Pick your poison (these all do effectively the same thing):
        lb watch -L inf
        lb watch -l inf
        lb watch --queue inf
        lb watch -L 99999999999999999999999

        You might also want to restrict the play queue when you only want 1000 random files for example:

        lb watch -u random -L 1000

    Offset the play queue:

        You can also offset the queue. For example if you want to skip one or ten media:

        lb watch -S 10  # offset ten from the top of an ordered query

    Repeat

        lt                  # listen to 120 random songs (DEFAULT_PLAY_QUEUE)
        lt --limit 5        # listen to FIVE songs
        lt -l inf -u random # listen to random songs indefinitely
        lt -s infinite      # listen to songs from the band infinite

    Constrain media by search:

        Audio files have many tags to readily search through so metadata like artist, album, and even mood are included in search.
        Video files have less consistent metadata and so only paths are included in search.

        lb watch --include happy  # only matches will be included
        lb watch -s happy         # equivalent

        lb watch --exclude sad   # matches will be excluded
        lb watch -E sad          # equivalent

        Double spaces are parsed as one space

        -s '  ost'        # will match OST and not ghost
        -s toy story      # will match '/folder/toy/something/story.mp3'
        -s 'toy  story'    # will match more strictly '/folder/toy story.mp3'

    Constrain media by arbitrary SQL expressions:

        lb watch --where audio_count = 2  # media which have two audio tracks
        lb watch -w "language = 'eng'"    # media which have an English language tag (this could be audio or subtitle)
        lb watch -w subtitle_count=0      # media that doesn't have subtitles

    Constrain media to duration (in minutes):

        lb watch --duration 20

        lb watch -d 6  # 6 mins ±10 percent (ie. between 5 and 7 mins)
        lb watch -d-6  # less than 6 mins
        lb watch -d+6  # more than 6 mins

        Can be specified multiple times:

        lb watch -d+5 -d-7  # should be similar to -d 6

        If you want exact time use `where`

        lb watch --where 'duration=6*60'

    Constrain media to file size (in megabytes):

        lb watch --size 20

        lb watch -z 6  # 6 MB ±10 percent (ie. between 5 and 7 MB)
        lb watch -z-6  # less than 6 MB
        lb watch -z+6  # more than 6 MB

    Constrain media by throughput:

        Bitrate information is not explicitly saved but you can use file size and duration as a proxy:

        wt -w 'size/duration<50000'

    Constrain media to portrait orientation video:

        lb watch --portrait
        lb watch -w 'width<height' # equivalent

    Specify media play order:

        lb watch --sort duration   # play shortest media first
        lb watch -u duration desc  # play longest media first

        You can use multiple SQL ORDER BY expressions

        lb watch -u subtitle_count > 0 desc # play media that has at least one subtitle first

    Play media in order (similarly named episodes):

        lb watch --play-in-order

        There are multiple strictness levels of --play-in-order.
        If things aren't playing in order try adding more `O`s:

        lb watch -O    # normal
        lb watch -OO   # slower, more complex algorithm
        lb watch -OOO  # strict

    Post-actions -- choose what to do after playing:

        lb watch --post-action delete  # delete file after playing
        lb watch -k ask  # ask after each whether to keep or delete
        lb watch -k askkeep  # ask after each whether to move to a keep folder or delete

        The default location of the keep folder is ./keep/ relative to each individual media file
        You can change this by explicitly setting an absolute `keep-dir` path:

        lb watch -k askkeep --keep-dir /home/my/music/keep/

    Experimental options:

        Duration to play (in seconds) while changing the channel

        lb watch --interdimensional-cable 40
        lb watch -4dtv 40

positional arguments:
  database       Database file. If not specified a generic name will be used:
                 audio.db, video.db, fs.db, etc

options:
  -h, --help     show this help message and exit
  --verbose, -v
```

## $ lb filesystem -h

```shell
usage: lb filesystem [database] [optional args]

    Control playback:

        To stop playback press Ctrl-C in either the terminal or mpv

        Create global shortcuts in your desktop environment by sending commands to mpv_socket:

        echo 'playlist-next force' | socat - /tmp/mpv_socket

    If not specified, filesystem will try to read fs.db in the working directory:

        lb filesystem
        lb filesystem ./my/other/database/is-a/db.db

    Override the default player (mpv):

        lb does a lot of things to try to automatically use your preferred media player
        but if it doesn't guess right you can make it explicit:

        lb filesystem --player "vlc --vlc-opts"

    Cast to chromecast groups:

        lb filesystem --cast --cast-to "Office pair"
        lb filesystem -ct "Office pair"  # equivalent

        If you don't know the exact name of your chromecast group run `catt scan`

    Print instead of play:

        Generally speaking, you should always be able to add `-p` to check what the play queue will look like before playing--even while using many other option simultaneously.
        The only exceptions that I can think of are `-OO` and `-OOO`. In those cases the results might lie.

        lb filesystem --print --limit 10  # print the next 10 files
        lb filesystem -p -L 10  # print the next 10 files
        lb filesystem -p  # be cautious about running -p on an unfiltered set because this will print _all_ the media

        Printing modes

        lb filesystem -p    # print in a table
        lb filesystem -p p  # equivalent
        lb filesystem -p a  # print an aggregate report
        lb filesystem -p f  # print fields -- useful for piping paths to utilities like xargs or GNU Parallel

        Check if you've downloaded something before

        lb filesystem -u duration -p -s 'title'

        Print an aggregate report of deleted media

        lb filesystem -w is_deleted=1 -p a
        ╒═══════════╤══════════════╤═════════╤═════════╕
        │ path      │ duration     │ size    │   count │
        ╞═══════════╪══════════════╪═════════╪═════════╡
        │ Aggregate │ 14 days, 23  │ 50.6 GB │   29058 │
        │           │ hours and 42 │         │         │
        │           │ minutes      │         │         │
        ╘═══════════╧══════════════╧═════════╧═════════╛
        Total duration: 14 days, 23 hours and 42 minutes

        Print an aggregate report of media that has no duration information (likely corrupt media)

        lb filesystem -w 'duration is null' -p a

        Print a list of videos which have below 1280px resolution

        lb wt -w 'width<1280' -p f

        View how much time you have listened to music

        lb lt -w play_count'>'0 -p a

        See how much video you have

        lb wt video.db -p a
        ╒═══════════╤═════════╤═════════╤═════════╕
        │ path      │   hours │ size    │   count │
        ╞═══════════╪═════════╪═════════╪═════════╡
        │ Aggregate │  145769 │ 37.6 TB │  439939 │
        ╘═══════════╧═════════╧═════════╧═════════╛
        Total duration: 16 years, 7 months, 19 days, 17 hours and 25 minutes

        View all the columns

        lb filesystem -p -L 1 --cols '*'

        Open ipython with all of your media

        lb filesystem -vv -p --cols '*'
        ipdb> len(db_resp)
        462219

    Set the play queue size:

        By default the play queue is 120. Long enough that you probably haven't noticed but short enough that the program is snappy.

        If you want everything in your play queue you can use the aid of infinity.

        Pick your poison (these all do effectively the same thing):
        lb filesystem -L inf
        lb filesystem -l inf
        lb filesystem --queue inf
        lb filesystem -L 99999999999999999999999

        You might also want to restrict the play queue when you only want 1000 random files for example:

        lb filesystem -u random -L 1000

    Offset the play queue:

        You can also offset the queue. For example if you want to skip one or ten media:

        lb filesystem -S 10  # offset ten from the top of an ordered query

    Repeat

        lt                  # listen to 120 random songs (DEFAULT_PLAY_QUEUE)
        lt --limit 5        # listen to FIVE songs
        lt -l inf -u random # listen to random songs indefinitely
        lt -s infinite      # listen to songs from the band infinite

    Constrain media by search:

        Audio files have many tags to readily search through so metadata like artist, album, and even mood are included in search.
        Video files have less consistent metadata and so only paths are included in search.

        lb filesystem --include happy  # only matches will be included
        lb filesystem -s happy         # equivalent

        lb filesystem --exclude sad   # matches will be excluded
        lb filesystem -E sad          # equivalent

        Double spaces are parsed as one space

        -s '  ost'        # will match OST and not ghost
        -s toy story      # will match '/folder/toy/something/story.mp3'
        -s 'toy  story'    # will match more strictly '/folder/toy story.mp3'

    Constrain media by arbitrary SQL expressions:

        lb filesystem --where audio_count = 2  # media which have two audio tracks
        lb filesystem -w "language = 'eng'"    # media which have an English language tag (this could be audio or subtitle)
        lb filesystem -w subtitle_count=0      # media that doesn't have subtitles

    Constrain media to duration (in minutes):

        lb filesystem --duration 20

        lb filesystem -d 6  # 6 mins ±10 percent (ie. between 5 and 7 mins)
        lb filesystem -d-6  # less than 6 mins
        lb filesystem -d+6  # more than 6 mins

        Can be specified multiple times:

        lb filesystem -d+5 -d-7  # should be similar to -d 6

        If you want exact time use `where`

        lb filesystem --where 'duration=6*60'

    Constrain media to file size (in megabytes):

        lb filesystem --size 20

        lb filesystem -z 6  # 6 MB ±10 percent (ie. between 5 and 7 MB)
        lb filesystem -z-6  # less than 6 MB
        lb filesystem -z+6  # more than 6 MB

    Constrain media by throughput:

        Bitrate information is not explicitly saved but you can use file size and duration as a proxy:

        wt -w 'size/duration<50000'

    Constrain media to portrait orientation video:

        lb filesystem --portrait
        lb filesystem -w 'width<height' # equivalent

    Specify media play order:

        lb filesystem --sort duration   # play shortest media first
        lb filesystem -u duration desc  # play longest media first

        You can use multiple SQL ORDER BY expressions

        lb filesystem -u subtitle_count > 0 desc # play media that has at least one subtitle first

    Play media in order (similarly named episodes):

        lb filesystem --play-in-order

        There are multiple strictness levels of --play-in-order.
        If things aren't playing in order try adding more `O`s:

        lb filesystem -O    # normal
        lb filesystem -OO   # slower, more complex algorithm
        lb filesystem -OOO  # strict

    Post-actions -- choose what to do after playing:

        lb filesystem --post-action delete  # delete file after playing
        lb filesystem -k ask  # ask after each whether to keep or delete
        lb filesystem -k askkeep  # ask after each whether to move to a keep folder or delete

        The default location of the keep folder is ./keep/ relative to each individual media file
        You can change this by explicitly setting an absolute `keep-dir` path:

        lb filesystem -k askkeep --keep-dir /home/my/music/keep/

    Experimental options:

        Duration to play (in seconds) while changing the channel

        lb filesystem --interdimensional-cable 40
        lb filesystem -4dtv 40

positional arguments:
  database       Database file. If not specified a generic name will be used:
                 audio.db, video.db, fs.db, etc

options:
  -h, --help     show this help message and exit
  --verbose, -v
```

## $ lb tubeadd -h

```shell
usage: lb tubeadd [database] playlists ...

    Create a tube database / add playlists or videos to an existing database

        lb tubeadd educational.db https://www.youtube.com/c/BranchEducation/videos

positional arguments:
  database
  playlists

options:
  -h, --help            show this help message and exit
  --yt-dlp-config KEY=VALUE, -yt-dlp-config KEY=VALUE
                        Add key/value pairs to override or extend default yt-
                        dlp configuration
  --safe, -safe         Skip generic URLs
  --verbose, -v
```

## $ lb tubeupdate -h

```shell
usage: lb tubeupdate [--optimize] [database] [playlists ...]

    Fetch the latest videos from every playlist in your database

        lb tubeupdate educational.db

    Or limit to specific ones...

        lb tubeupdate educational.db https://www.youtube.com/channel/UCBsEUcR-ezAuxB2WlfeENvA/videos ...

    Run with --optimize to add indexes (might speed up searching but the size will increase):

        lb tubeupdate --optimize examples/music.tl.db ''

positional arguments:
  database
  playlists

options:
  -h, --help            show this help message and exit
  --optimize            Optimize Database
  --yt-dlp-config KEY=VALUE, -yt-dlp-config KEY=VALUE
                        Add key/value pairs to override or extend default yt-
                        dlp configuration
  --safe, -safe         Skip generic URLs
  --verbose, -v
```

## $ lb tubelist -h

```shell
usage: lb tubelist [database] [--print {p,f,a}] [--delete ...]

    List of Playlists

        lb tubelist
        ╒══════════╤════════════════════╤══════════════════════════════════════════════════════════════════════════╕
        │ ie_key   │ title              │ path                                                                     │
        ╞══════════╪════════════════════╪══════════════════════════════════════════════════════════════════════════╡
        │ Youtube  │ Highlights of Life │ https://www.youtube.com/playlist?list=PL7gXS9DcOm5-O0Fc1z79M72BsrHByda3n │
        ╘══════════╧════════════════════╧══════════════════════════════════════════════════════════════════════════╛

    Aggregate Report of Videos in each Playlist

        lb tubelist -p a
        ╒══════════╤════════════════════╤══════════════════════════════════════════════════════════════════════════╤═══════════════╤═════════╕
        │ ie_key   │ title              │ path                                                                     │ duration      │   count │
        ╞══════════╪════════════════════╪══════════════════════════════════════════════════════════════════════════╪═══════════════╪═════════╡
        │ Youtube  │ Highlights of Life │ https://www.youtube.com/playlist?list=PL7gXS9DcOm5-O0Fc1z79M72BsrHByda3n │ 53.28 minutes │      15 │
        ╘══════════╧════════════════════╧══════════════════════════════════════════════════════════════════════════╧═══════════════╧═════════╛
        1 playlist
        Total duration: 53.28 minutes

    Print only playlist urls:

        Useful for piping to other utilities like xargs or GNU Parallel.

        lb tubelist -p f
        https://www.youtube.com/playlist?list=PL7gXS9DcOm5-O0Fc1z79M72BsrHByda3n

    Remove a playlist/channel and all linked videos:

        lb tubelist --remove https://vimeo.com/canal180

positional arguments:
  database

options:
  -h, --help     show this help message and exit
  -v, --verbose
```

## $ lb tubewatch -h

```shell
usage: lb tubewatch [database] [optional args]

    Control playback:

        To stop playback press Ctrl-C in either the terminal or mpv

        Create global shortcuts in your desktop environment by sending commands to mpv_socket:

        echo 'playlist-next force' | socat - /tmp/mpv_socket

    If not specified, tubewatch will try to read tube.db in the working directory:

        lb tubewatch
        lb tubewatch ./my/other/database/is-a/db.db

    Override the default player (mpv):

        lb does a lot of things to try to automatically use your preferred media player
        but if it doesn't guess right you can make it explicit:

        lb tubewatch --player "vlc --vlc-opts"

    Cast to chromecast groups:

        lb tubewatch --cast --cast-to "Office pair"
        lb tubewatch -ct "Office pair"  # equivalent

        If you don't know the exact name of your chromecast group run `catt scan`

    Print instead of play:

        Generally speaking, you should always be able to add `-p` to check what the play queue will look like before playing--even while using many other option simultaneously.
        The only exceptions that I can think of are `-OO` and `-OOO`. In those cases the results might lie.

        lb tubewatch --print --limit 10  # print the next 10 files
        lb tubewatch -p -L 10  # print the next 10 files
        lb tubewatch -p  # be cautious about running -p on an unfiltered set because this will print _all_ the media

        Printing modes

        lb tubewatch -p    # print in a table
        lb tubewatch -p p  # equivalent
        lb tubewatch -p a  # print an aggregate report
        lb tubewatch -p f  # print fields -- useful for piping paths to utilities like xargs or GNU Parallel

        Check if you've downloaded something before

        lb tubewatch -u duration -p -s 'title'

        Print an aggregate report of deleted media

        lb tubewatch -w is_deleted=1 -p a
        ╒═══════════╤══════════════╤═════════╤═════════╕
        │ path      │ duration     │ size    │   count │
        ╞═══════════╪══════════════╪═════════╪═════════╡
        │ Aggregate │ 14 days, 23  │ 50.6 GB │   29058 │
        │           │ hours and 42 │         │         │
        │           │ minutes      │         │         │
        ╘═══════════╧══════════════╧═════════╧═════════╛
        Total duration: 14 days, 23 hours and 42 minutes

        Print an aggregate report of media that has no duration information (likely corrupt media)

        lb tubewatch -w 'duration is null' -p a

        Print a list of videos which have below 1280px resolution

        lb wt -w 'width<1280' -p f

        View how much time you have listened to music

        lb lt -w play_count'>'0 -p a

        See how much video you have

        lb wt video.db -p a
        ╒═══════════╤═════════╤═════════╤═════════╕
        │ path      │   hours │ size    │   count │
        ╞═══════════╪═════════╪═════════╪═════════╡
        │ Aggregate │  145769 │ 37.6 TB │  439939 │
        ╘═══════════╧═════════╧═════════╧═════════╛
        Total duration: 16 years, 7 months, 19 days, 17 hours and 25 minutes

        View all the columns

        lb tubewatch -p -L 1 --cols '*'

        Open ipython with all of your media

        lb tubewatch -vv -p --cols '*'
        ipdb> len(db_resp)
        462219

    Set the play queue size:

        By default the play queue is 120. Long enough that you probably haven't noticed but short enough that the program is snappy.

        If you want everything in your play queue you can use the aid of infinity.

        Pick your poison (these all do effectively the same thing):
        lb tubewatch -L inf
        lb tubewatch -l inf
        lb tubewatch --queue inf
        lb tubewatch -L 99999999999999999999999

        You might also want to restrict the play queue when you only want 1000 random files for example:

        lb tubewatch -u random -L 1000

    Offset the play queue:

        You can also offset the queue. For example if you want to skip one or ten media:

        lb tubewatch -S 10  # offset ten from the top of an ordered query

    Repeat

        lt                  # listen to 120 random songs (DEFAULT_PLAY_QUEUE)
        lt --limit 5        # listen to FIVE songs
        lt -l inf -u random # listen to random songs indefinitely
        lt -s infinite      # listen to songs from the band infinite

    Constrain media by search:

        Audio files have many tags to readily search through so metadata like artist, album, and even mood are included in search.
        Video files have less consistent metadata and so only paths are included in search.

        lb tubewatch --include happy  # only matches will be included
        lb tubewatch -s happy         # equivalent

        lb tubewatch --exclude sad   # matches will be excluded
        lb tubewatch -E sad          # equivalent

        Double spaces are parsed as one space

        -s '  ost'        # will match OST and not ghost
        -s toy story      # will match '/folder/toy/something/story.mp3'
        -s 'toy  story'    # will match more strictly '/folder/toy story.mp3'

    Constrain media by arbitrary SQL expressions:

        lb tubewatch --where audio_count = 2  # media which have two audio tracks
        lb tubewatch -w "language = 'eng'"    # media which have an English language tag (this could be audio or subtitle)
        lb tubewatch -w subtitle_count=0      # media that doesn't have subtitles

    Constrain media to duration (in minutes):

        lb tubewatch --duration 20

        lb tubewatch -d 6  # 6 mins ±10 percent (ie. between 5 and 7 mins)
        lb tubewatch -d-6  # less than 6 mins
        lb tubewatch -d+6  # more than 6 mins

        Can be specified multiple times:

        lb tubewatch -d+5 -d-7  # should be similar to -d 6

        If you want exact time use `where`

        lb tubewatch --where 'duration=6*60'

    Constrain media to file size (in megabytes):

        lb tubewatch --size 20

        lb tubewatch -z 6  # 6 MB ±10 percent (ie. between 5 and 7 MB)
        lb tubewatch -z-6  # less than 6 MB
        lb tubewatch -z+6  # more than 6 MB

    Constrain media by throughput:

        Bitrate information is not explicitly saved but you can use file size and duration as a proxy:

        wt -w 'size/duration<50000'

    Constrain media to portrait orientation video:

        lb tubewatch --portrait
        lb tubewatch -w 'width<height' # equivalent

    Specify media play order:

        lb tubewatch --sort duration   # play shortest media first
        lb tubewatch -u duration desc  # play longest media first

        You can use multiple SQL ORDER BY expressions

        lb tubewatch -u subtitle_count > 0 desc # play media that has at least one subtitle first

    Play media in order (similarly named episodes):

        lb tubewatch --play-in-order

        There are multiple strictness levels of --play-in-order.
        If things aren't playing in order try adding more `O`s:

        lb tubewatch -O    # normal
        lb tubewatch -OO   # slower, more complex algorithm
        lb tubewatch -OOO  # strict

    Post-actions -- choose what to do after playing:

        lb tubewatch --post-action delete  # delete file after playing
        lb tubewatch -k ask  # ask after each whether to keep or delete
        lb tubewatch -k askkeep  # ask after each whether to move to a keep folder or delete

        The default location of the keep folder is ./keep/ relative to each individual media file
        You can change this by explicitly setting an absolute `keep-dir` path:

        lb tubewatch -k askkeep --keep-dir /home/my/music/keep/

    Experimental options:

        Duration to play (in seconds) while changing the channel

        lb tubewatch --interdimensional-cable 40
        lb tubewatch -4dtv 40

positional arguments:
  database       Database file. If not specified a generic name will be used:
                 audio.db, video.db, fs.db, etc

options:
  -h, --help     show this help message and exit
  --verbose, -v
```

## $ lb tubelisten -h

```shell
usage: lb tubelisten [database] [optional args]

    Control playback:

        To stop playback press Ctrl-C in either the terminal or mpv

        Create global shortcuts in your desktop environment by sending commands to mpv_socket:

        echo 'playlist-next force' | socat - /tmp/mpv_socket

    If not specified, tubelisten will try to read tube.db in the working directory:

        lb tubelisten
        lb tubelisten ./my/other/database/is-a/db.db

    Override the default player (mpv):

        lb does a lot of things to try to automatically use your preferred media player
        but if it doesn't guess right you can make it explicit:

        lb tubelisten --player "vlc --vlc-opts"

    Cast to chromecast groups:

        lb tubelisten --cast --cast-to "Office pair"
        lb tubelisten -ct "Office pair"  # equivalent

        If you don't know the exact name of your chromecast group run `catt scan`

    Print instead of play:

        Generally speaking, you should always be able to add `-p` to check what the play queue will look like before playing--even while using many other option simultaneously.
        The only exceptions that I can think of are `-OO` and `-OOO`. In those cases the results might lie.

        lb tubelisten --print --limit 10  # print the next 10 files
        lb tubelisten -p -L 10  # print the next 10 files
        lb tubelisten -p  # be cautious about running -p on an unfiltered set because this will print _all_ the media

        Printing modes

        lb tubelisten -p    # print in a table
        lb tubelisten -p p  # equivalent
        lb tubelisten -p a  # print an aggregate report
        lb tubelisten -p f  # print fields -- useful for piping paths to utilities like xargs or GNU Parallel

        Check if you've downloaded something before

        lb tubelisten -u duration -p -s 'title'

        Print an aggregate report of deleted media

        lb tubelisten -w is_deleted=1 -p a
        ╒═══════════╤══════════════╤═════════╤═════════╕
        │ path      │ duration     │ size    │   count │
        ╞═══════════╪══════════════╪═════════╪═════════╡
        │ Aggregate │ 14 days, 23  │ 50.6 GB │   29058 │
        │           │ hours and 42 │         │         │
        │           │ minutes      │         │         │
        ╘═══════════╧══════════════╧═════════╧═════════╛
        Total duration: 14 days, 23 hours and 42 minutes

        Print an aggregate report of media that has no duration information (likely corrupt media)

        lb tubelisten -w 'duration is null' -p a

        Print a list of videos which have below 1280px resolution

        lb wt -w 'width<1280' -p f

        View how much time you have listened to music

        lb lt -w play_count'>'0 -p a

        See how much video you have

        lb wt video.db -p a
        ╒═══════════╤═════════╤═════════╤═════════╕
        │ path      │   hours │ size    │   count │
        ╞═══════════╪═════════╪═════════╪═════════╡
        │ Aggregate │  145769 │ 37.6 TB │  439939 │
        ╘═══════════╧═════════╧═════════╧═════════╛
        Total duration: 16 years, 7 months, 19 days, 17 hours and 25 minutes

        View all the columns

        lb tubelisten -p -L 1 --cols '*'

        Open ipython with all of your media

        lb tubelisten -vv -p --cols '*'
        ipdb> len(db_resp)
        462219

    Set the play queue size:

        By default the play queue is 120. Long enough that you probably haven't noticed but short enough that the program is snappy.

        If you want everything in your play queue you can use the aid of infinity.

        Pick your poison (these all do effectively the same thing):
        lb tubelisten -L inf
        lb tubelisten -l inf
        lb tubelisten --queue inf
        lb tubelisten -L 99999999999999999999999

        You might also want to restrict the play queue when you only want 1000 random files for example:

        lb tubelisten -u random -L 1000

    Offset the play queue:

        You can also offset the queue. For example if you want to skip one or ten media:

        lb tubelisten -S 10  # offset ten from the top of an ordered query

    Repeat

        lt                  # listen to 120 random songs (DEFAULT_PLAY_QUEUE)
        lt --limit 5        # listen to FIVE songs
        lt -l inf -u random # listen to random songs indefinitely
        lt -s infinite      # listen to songs from the band infinite

    Constrain media by search:

        Audio files have many tags to readily search through so metadata like artist, album, and even mood are included in search.
        Video files have less consistent metadata and so only paths are included in search.

        lb tubelisten --include happy  # only matches will be included
        lb tubelisten -s happy         # equivalent

        lb tubelisten --exclude sad   # matches will be excluded
        lb tubelisten -E sad          # equivalent

        Double spaces are parsed as one space

        -s '  ost'        # will match OST and not ghost
        -s toy story      # will match '/folder/toy/something/story.mp3'
        -s 'toy  story'    # will match more strictly '/folder/toy story.mp3'

    Constrain media by arbitrary SQL expressions:

        lb tubelisten --where audio_count = 2  # media which have two audio tracks
        lb tubelisten -w "language = 'eng'"    # media which have an English language tag (this could be audio or subtitle)
        lb tubelisten -w subtitle_count=0      # media that doesn't have subtitles

    Constrain media to duration (in minutes):

        lb tubelisten --duration 20

        lb tubelisten -d 6  # 6 mins ±10 percent (ie. between 5 and 7 mins)
        lb tubelisten -d-6  # less than 6 mins
        lb tubelisten -d+6  # more than 6 mins

        Can be specified multiple times:

        lb tubelisten -d+5 -d-7  # should be similar to -d 6

        If you want exact time use `where`

        lb tubelisten --where 'duration=6*60'

    Constrain media to file size (in megabytes):

        lb tubelisten --size 20

        lb tubelisten -z 6  # 6 MB ±10 percent (ie. between 5 and 7 MB)
        lb tubelisten -z-6  # less than 6 MB
        lb tubelisten -z+6  # more than 6 MB

    Constrain media by throughput:

        Bitrate information is not explicitly saved but you can use file size and duration as a proxy:

        wt -w 'size/duration<50000'

    Constrain media to portrait orientation video:

        lb tubelisten --portrait
        lb tubelisten -w 'width<height' # equivalent

    Specify media play order:

        lb tubelisten --sort duration   # play shortest media first
        lb tubelisten -u duration desc  # play longest media first

        You can use multiple SQL ORDER BY expressions

        lb tubelisten -u subtitle_count > 0 desc # play media that has at least one subtitle first

    Play media in order (similarly named episodes):

        lb tubelisten --play-in-order

        There are multiple strictness levels of --play-in-order.
        If things aren't playing in order try adding more `O`s:

        lb tubelisten -O    # normal
        lb tubelisten -OO   # slower, more complex algorithm
        lb tubelisten -OOO  # strict

    Post-actions -- choose what to do after playing:

        lb tubelisten --post-action delete  # delete file after playing
        lb tubelisten -k ask  # ask after each whether to keep or delete
        lb tubelisten -k askkeep  # ask after each whether to move to a keep folder or delete

        The default location of the keep folder is ./keep/ relative to each individual media file
        You can change this by explicitly setting an absolute `keep-dir` path:

        lb tubelisten -k askkeep --keep-dir /home/my/music/keep/

    Experimental options:

        Duration to play (in seconds) while changing the channel

        lb tubelisten --interdimensional-cable 40
        lb tubelisten -4dtv 40

positional arguments:
  database       Database file. If not specified a generic name will be used:
                 audio.db, video.db, fs.db, etc

options:
  -h, --help     show this help message and exit
  --verbose, -v
```

## $ lb tabsadd -h

```shell
usage: lb tabsadd --frequency {daily,weekly,monthly,quarterly,yearly} --category CATEGORY [--sanitize] [database] paths ...

    Adding one URL:

        lb tabsadd -f monthly -c travel --sanitize ~/lb/tabs.db https://old.reddit.com/r/Colombia/top/?sort=top&t=month

        Depending on your shell you may need to escape the URL (add quotes)

        If you use Fish shell know that you can enable features to make pasting easier:
            set -U fish_features stderr-nocaret qmark-noglob regex-easyesc ampersand-nobg-in-token

        Also I recommend turning Ctrl+Backspace into a super-backspace for repeating similar commands with long args:
            echo 'bind \b backward-kill-bigword' >> ~/.config/fish/config.fish

    Importing from a line-delimitated file:

        lb tabsadd -f yearly -c reddit --sanitize ~/lb/tabs.db (cat ~/mc/yearly-subreddit.cron)

positional arguments:
  database
  paths

options:
  -h, --help      show this help message and exit
  --sanitize, -s  Sanitize some common URL parameters
  -v, --verbose
```

## $ lb tabs -h

```shell
usage: lb tabs [database] [optional args]

    lb tabs is meant to run **once per day**. Here is how you would configure it with `crontab`:

        45 9 * * * DISPLAY=:0 lb tabs /home/my/tabs.db

    If things aren't working you can use `at` to simulate a similar environment as `cron`

        echo 'fish -c "export DISPLAY=:0 && lb tabs /full/path/to/tabs.db"' | at NOW

    You can also invoke tabs manually:

        lb tabs -L 1  # open one tab

    Print URLs

        lb-dev tabs -w "frequency='yearly'" -p
        ╒════════════════════════════════════════════════════════════════╤═════════════╤══════════════╕
        │ path                                                           │ frequency   │ time_valid   │
        ╞════════════════════════════════════════════════════════════════╪═════════════╪══════════════╡
        │ https://old.reddit.com/r/Autonomia/top/?sort=top&t=year        │ yearly      │ Dec 31 1970  │
        ├────────────────────────────────────────────────────────────────┼─────────────┼──────────────┤
        │ https://old.reddit.com/r/Cyberpunk/top/?sort=top&t=year        │ yearly      │ Dec 31 1970  │
        ├────────────────────────────────────────────────────────────────┼─────────────┼──────────────┤
        │ https://old.reddit.com/r/ExperiencedDevs/top/?sort=top&t=year  │ yearly      │ Dec 31 1970  │

        ...

        ╘════════════════════════════════════════════════════════════════╧═════════════╧══════════════╛

    View how many yearly tabs you have:

        lb-dev tabs -w "frequency='yearly'" -p a
        ╒═══════════╤═════════╕
        │ path      │   count │
        ╞═══════════╪═════════╡
        │ Aggregate │     134 │
        ╘═══════════╧═════════╛

positional arguments:
  database              Database file. If not specified a generic name will be
                        used: audio.db, video.db, fs.db, etc (default:
                        tabs.db)

options:
  -h, --help            show this help message and exit
  --sort SORT [SORT ...], -u SORT [SORT ...]
  --where WHERE [WHERE ...], -w WHERE [WHERE ...]
  --include INCLUDE [INCLUDE ...], -s INCLUDE [INCLUDE ...], --search INCLUDE [INCLUDE ...]
  --exclude EXCLUDE [EXCLUDE ...], -E EXCLUDE [EXCLUDE ...], -e EXCLUDE [EXCLUDE ...]
  --print [PRINT], -p [PRINT]
  --cols [COLS ...], -cols [COLS ...], -col [COLS ...]
                        Include a non-standard column when printing (default:
                        None)
  --limit LIMIT, -L LIMIT, -l LIMIT, -queue LIMIT, --queue LIMIT
  --skip SKIP, -S SKIP
  --db DB, -db DB
  --verbose, -v
```
