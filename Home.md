Welcome to the AVIGenerator wiki!
If you are here, you need the implementation of **A UNCOMPRESSED AVI without sounds** (without OpenDML AVI format file extentions).
The References:
1. https://docs.microsoft.com/en-us/windows/desktop/directshow/avi-riff-file-reference - the main AVI guide
2. http://abdelrahmanhamed.blogspot.com/2006/09/avi-file-format.html - some info about chunks of the 'movi' list.
3. https://www.fourcc.org/codecs.php - codecs (if you need a compressed AVI)
4. https://www.sno.phy.queensu.ca/~phil/exiftool/TagNames/RIFF.html - RIFF Tags

The section 1: The common structure of AVI
The follow structure was implemented in this project:
RIFF ('AVI '
      LIST ('hdrl'
            'avih'(<Main AVI Header>)
            LIST ('strl'
                  'strh'(<Stream header>)
                  'strf'(<Stream format>)
                 )
           )
      LIST ('movi'
            '00db'(frame 1)
            '00db'(frame 2)
            ...
            '00db'(frame n)
           )
     )

 