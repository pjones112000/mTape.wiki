Welcome to the mTape wiki!

I have an unusually large amount of content that needs to be backed up and while cloud-based backup works fine, it's very slow and even slower and more cumbersome to restore.  I wanted a solution for backing up a mixed environment setup to something local that while often stale would be a better starting place than a complete restore from the cloud.  I originally bought a hard drive docking bay that would allow for hot swapping SATA hard drives; however, I quickly found that backup solutions that support removable media use the Windows API to identify what IS removable and SATA drives are not typically considered removable.  So, years ago I remembered that there are tape backup solutions that would of course support multiple media....yeah, USED to be.  Most backup software doesn't support tape any longer and those that do not support tape spanning, tape swapping, etc.... unless you get into enterprise-class software that is just too expensive for my needs.  I tried Bacula; however, only portions of it work in Windows and after using iSCSI I was able to get it working in a Linux environment but would frequently have problems with tapes filling up quicker than they should (200mb or less on a tape that should be 800gb - 1.5tb) and could never figure out why.  So, I started down the Linux mt path with bash scripts and got quite a way, but....there was no ability to resume an aborted backup, etc....  

Long story short, I started looking for an mt utility for Windows and what I could find fell very short or was started but abandoned years ago....so, I started to see if I could write my own and it turned out to be not so difficult.  I duplicated some of the basic mt commands and then started adding features that would meet my needs instead of writing automations for mt...

This is only about 5 days worth of work and testing, so it is still very much in the development stages but is at a point that it needs further testing and needs to be source code managed.

If you decide to download and test/use....please be aware that it is VERY much in the early development stages and while it "might" meet my immediate needs it hasn't been fully tested and may/may not function as intended.

Now, for what it CAN do:

There are several mt commands that have been replicated:

    [[load|load]]     - Load a tape
    [[eject|eject]]   - Eject a tape
    [[weof/eof|oef]]  - Write an EOF marker
    [[fsf|fsf]]       - Forward space n file marks
    [[bsf|bsf]]       - Backward space n file marks
    [[rewind|rewind]] - Rewind the tape (i.e. seek location 0)
    [[retention|retention]] - SHOULD go to the end of the tape and then rewind (untested)
    [[eod|eod]]        - Seek to the end of data
    [[seekl|seekl]]    - Seeks to the specified logical location on tape
    [[tell|tell]]      - Prints the current logical location on tape
    [[erase||erase]]   - Long erase of the tape (untested)
    [[lock|lock]]      - Locks the tape door
    [[unlock|unlock]]  - Unlocks the tape door
    [[compression|compression]] - Enabled/Disables hardware compression

    mt switches used
    --version           - Displays mTapes version and copyright information (Note: author is using the name White Chapel 
                          Software, Inc.)
    -h                  - Short list of commands and syntax
    -f                  - Specify the tape drive (Windows uses the path \\.\tape# but you only need the tape# portion)  The 
                          default is tape0 if not specified
                
    Added switches
    --help              - Mimic's the Linux mt manpage, displays detailed command information and syntax.
    --newtape           - Script to execute when a new tape is required.  May be a DOS batch file or my own simple scripting 
                          language  [[mtape script|script]]

    New commands added:
    [[status||status]] - Prints a tabular list of files and file details and which tape they are on.
    [[write|write]]    - Writes the specified file/directory to tape starting at current location
    [[writelist|writelist]] - Writes the specified list of files to tape starting at current location
    [[init|init]]      - Initialized the tape library (i.e. delete database and create tables)
    [[delete|delete]]  - Marks the specified file deleted in the tape library (not tape)
    [[resume||resume]] - Resumes the write from the last written file
    [[append|append]]  - Seeks to the last written file and writes the specified file/directory to tape from there (same as 
                         writefile but go to specified location first




