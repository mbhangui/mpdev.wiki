# NAME

librefm-scrobbler - librefm scrobbler

# SYNOPSIS

librefm-scrobbler \[*option*\]

# DESCRIPTION

A librefm.fm (https://libre.fm/) scrobbler for **mpdev**(1) /
**mpdwatch**(1).

librefm-scrobbler has been cloned from
https://goto.pachanka.org/moc-scrobbler.

librefm-scrobbler is a command line scrobbler for libre.fm written as a
bourne shell script.

    USAGE: librefm-scrobbler [OPTIONS]

    OPTIONS:

    Help:
        --help
        --help-connect
        --help-scrobble

    About:
        --version 
        --about

    Connecting:
        --connect --api_key --api_sec

    Scrobbling:
        --artist --track --duration

    Trackinfo
        --info --artist --track

    Love:
        --love --artist --track --duration

    UnLove:
        --unlove --artist --track --duration

    Update Current Song:
        --update --artist --track --duration

    Stop:
        --stop

# Configuration

Run the connect command and follow the instructions:

    $ librefm-scrobbler --connect

You need to have your own \[last.fm API
keys\](https://www.last.fm/api/account/create). Note that the last.fm
API key works for libre.fm

    $ librefm-scrobbler --connect --api_key="abc123" --api_sec="xyz890"

After you have added the connection you should have a
\`librefm-scrobbler.conf\` file in \`~/.config/librefm-scrobbler/\`

Other examples:

    Scrobble a track
    $ librefm-scrobbler --artist="test artist" --album="test album"     --track="test track"  --duration=420

    Love a track which has been scrobbled
    $ librefm-scrobbler --love --artist="test artist" --album="test album"     --track="test track"  --duration=420

# SEE ALSO
mpd(1)
[mpdev(1)](https://github.com/mbhangui/mpdev/wiki/mpdev.1),
mpdwatch(1)
[lastfm-scrobbler(1)](https://github.com/mbhangui/mpdev/wiki/lastfm-scrobbler.1),
