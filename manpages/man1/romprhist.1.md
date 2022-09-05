# NAME

romprhist - update ratings in stats,, sticker db or both from RompR
player

# SYNOPSYS

**romprhist *options***

# DESCRIPTION

romprhist displays history of songs plays since the last checkpoint. You
can create a checkpoing by using the --update-chkpoint option. With the
--update-stats or the --update-sticker option, romprhist will obtain the
rating from RompR MySQL database and update the value in stats.db or
sticker.db database used my mpdev(1), mpdplaylist(1).

**romprhist** is no longer needed for updating stats.db or sticker.db if
you are running mpdev(1).

# OPTIONS

**--verbose**  
Set verbose output. You can increase verbosity by specifying it multiple
times

<!-- -->

**--sql**  
generate sql statements in /tmp/stats.sql, /tmp/sticker.sql

<!-- -->

**--update-chkpoint**  
reset checkpoint

<!-- -->

**--update-stats**  
updates stats sqlite db

<!-- -->

**--update-sticker**  
updates sticker sqlite db

# SEE ALSO
[mpdev(1)](https://github.com/mbhangui/mpdev/wiki/mpdev.1),
[mpdplaylist(1)](https://github.com/mbhangui/mpdev/wiki/mpdplaylist.1),
mpd(1)
mpd.conf(5)
