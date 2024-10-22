# NAME

lastfm-scrobbler - lastfm scrobbler

# SYNOPSIS

lastfm-scrobbler \[*option*\]

# DESCRIPTION

A lastfm.fm (https://last.fm/) scrobbler for **mpdev**(1) /
**mpdwatch**(1).

lastfm-scrobbler has been cloned from
https://goto.pachanka.org/moc-scrobbler.

lastfm-scrobbler is a command line scrobbler for last.fm written as a
bourne shell script.

    USAGE: lastfm-scrobbler [OPTIONS]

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

    $ lastfm-scrobbler --connect

You need to have your own \[last.fm API keys\]
(https://www.last.fm/api/account/create).

    $ lastfm-scrobbler --connect --api_key="abc123" --api_sec="xyz890"

After you have added the connection you should have a
\`lastfm-scrobbler.conf\` file in \`~/.config/lastfm-scrobbler/\`

Other examples:

    Scrobble a track
    $ lastfm-scrobbler --artist="test artist" --album="test album" --track="test track"  --duration=420

    Love a track which has been scrobbled
    $ lastfm-scrobbler --love --artist="test artist" --album="test album" --track="test track"  --duration=420

# SEE ALSO
mpd(1)
[mpdev(1)](https://github.com/mbhangui/mpdev/wiki/mpdev.1),
mpdwatch(1)
[librefm-scrobbler(1)](https://github.com/mbhangui/mpdev/wiki/librefm-scrobbler.1),
