# NAME

transfer_play - Transfer mpd playlist from one host to another

# SYNOPSYS

**transfer_play *src* *dest***

# DESCRIPTION

**transfer_play** transfers your mpd(1) playlist from one host to
another. It uses the value of *state_file* parameter in mpd.conf(5) to
get the current playlist and uses mpc(1) to load the playlist on *dest*

# SEE ALSO
mpd(1)
[mpdev(1)](https://github.com/mbhangui/mpdev/wiki/mpdev.1),
mpd.conf(5)
