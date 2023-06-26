# NAME

mpdev_rename - rename records in mpdev stats/sicker database

# SYNOPSIS

mpdev_rename --stats-db=path_to_stats.db --query --pattern=*patt*

or

mpdev_rename --stats-db=path_to_stats.db --pattern=*patt* --string=*str*
--replacement=*repl*

# DESCRIPTION

**mpdev_rename**(1) helps in rename records in sticker or stats db when
you physically rename a music file. It allows you to retain the
playcounts and ratings for a song, which would otherwise be lost by song
rename.

It can operate in query mode (--query option) or replacement mode
(--string and --replacement options)

# OPTIONS

**--query**  
query the database for the records matching *patt*

<!-- -->

**--pattern**=*patt*  
Use *patt* for matching records

<!-- -->

**--string** *str*  
String to replace

<!-- -->

**--replacement** *repl*  
Each record found will have *str* replaced by *repl*

# EXAMPLES

    1 Find all records in the folder Music/Jethro Tull/Misc/1978*
    # mpdev_rename --stats-db=./stats.db --query  --pattern='Jethro Tull/1978%'

    2 Move all the above files to Music/Jethro Tull/Misc
    # cd Music/Jethro Tull/1978* Music/Jethro Tull/Misc
    # mpdev_rename --stats-db=./stats.db --pattern='Jethro Tull/1978%'
        --string="Jethro Tull" --replacement="Jethro Tull/Misc"

    Here Music refers to value of music_directory in mpd.conf(5)

# REPORTING BUGS

If you find a bug, please report it at
https://github.com/mbhangui/mpdev/issues

# COPYRIGHT

Copyright (c) 2020 Manvendra Bhangui \<mpdev@indimail.org\>

Free use of this software is granted under the terms of the GNU General
Public License (GPLv2).

# AUTHOR

Manvendra Bhangui \<manvendra@indimail.org\>

# SEE ALSO
mpd(1)
mpd.conf(5)
sqlite3(1)
[mpdev(1)](https://github.com/mbhangui/mpdev/wiki/mpdev.1),
[mpdev_update(1)](https://github.com/mbhangui/mpdev/wiki/mpdev_update.1),
[mpdev_cleanup(1)](https://github.com/mbhangui/mpdev/wiki/mpdev_cleanup.1)
