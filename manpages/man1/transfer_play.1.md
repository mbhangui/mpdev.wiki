# NAME

transfer_play - Transfer mpd playlist from one host to another

# SYNOPSYS

**transfer_play \[--play\] \[--no-rm\] *src* *dest***

# DESCRIPTION

**transfer_play** transfers your mpd(1) playlist from one *src* to
*dest*. It uses the value of *state_file* parameter in mpd.conf(5) to
get the current playlist on *src*. It the uses mpc(1) to load the
playlist on *dest*.

# OPTIONS

Known values for OPTION are:

--play start playing on destination after transferring current playlist

--no-rm Do not remove current playlist from source after transfer

# SEE ALSO
mpd(1)
[mpdev(1)](https://github.com/mbhangui/mpdev/wiki/mpdev.1),
[mpdplaylist(1)](https://github.com/mbhangui/mpdev/wiki/mpdplaylist.1),
mpd.conf(5)
