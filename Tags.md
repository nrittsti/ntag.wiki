# Tag Mapping

|                      | ID3v23     | ID3v24         | MP4                            | Vorbis Comment             | ASF                              |
| -------------------- | ---------- | -------------- | ------------------------------ | -------------------------- | -------------------------------- |
| **Artwork**          | APIC       | *              | covr                           | METDATABLOCKDATAPICTURE    | WM/Picture                       |
| **Rating**           | POPM       | *              | rate                           | RATING                     | WM/SharedUserRating              |
| **Title**            | TIT2       | *              | @nam                           | TITLE                      | Title                            |
| **Artist**           | TPE1       | *              | @ART                           | ARTIST                     | Author                           |
| **Album**            | TALB       | *              | @alb                           | ALBUM                      | WM/AlbumTitle                    |
| **Album-Artist**     | TPE2       | *              | aART                           | ALBUMARTIST                | WM/AlbumArtist                   |
| **Track**            | TRCK       | *              | trkn                           | TRACKNUMBER<br/>TRACKTOTAL | WM/TrackNumber<br/>WM/TrackTotal |
| **Disc**             | TPOS       | *              | disk                           | DISCTOTAL                  | WM/PartOfSet<br/>WM/DiscTotal    |
| **Composer**         | TCOM       | *              | @wrt                           | COMPOSER                   | WM/Composer                      |
| **Language**         | TLAN       | *              | ----:com.apple.iTunes:LANGUAGE | LANGUAGE                   | WM/Language                      |
| **Year**             | TYER       | TDRC           | @day                           | DATE                       | WM/Year                          |
| **Date**             | TDAT<br/>TYER *(1)* | TDOR<br/>TDRC<br/>TDRL *(1)* | @day                           | DATE                       | WM/Year                          |
| **Genre** *(2)*     | TCON | *              | @gen                           | GENRE                      | WM/Genre                         |
| **Compilation Flag** | TCMP       | *              | cpil                           | COMPILATION                | WM/IsCompilation                 |
| **Lyrics**           | USLT       | *              | ©lyr                           | LYRICS                     | WM/Lyrics                        |
| **Comment**          | COMM       | *              | ©cmt                           | COMMENT                    | WM/Comments                      |

*(1) configurable*

*(2) multiple genres are not widely supported by music players, so NTag saves only the first one*

