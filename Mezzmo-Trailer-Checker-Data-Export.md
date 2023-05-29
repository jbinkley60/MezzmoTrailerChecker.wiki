### CSV Data Export

Last updated May 30, 2023

The Mezzmo Trailer Checker Kodi Addon maintains a database on Mezzmo trailers and movies, a status on when the last time they were checked for local trailers, local trailer information and more.  The local trailer information is updated when new trailers are downloaded or new trailers and movies are added to Mezzmo. The local trailer information includes when it was added to the database, the local trailer name matched to the You Tube name,  trailer file size, trailer file size, trailer duration and more.  The checker database also contains a history file which tracks trailer changes over time.  Lastly, it can create a report of any movie in the Mezzmo database which doesn't have a trailer.  This can be handy for cleaning up your Mezzmo database.

The Mezzmo Trailer Checker can export this information into 3 files (meztrailers, mezhistory and meznotrail) by running the checker with the csv option.

For example:  **trailer_checker.py csv trailer**

<br>

Here are the fields in the three CSV files: <br>

**mTrailers table**  <br>

|      Field Name       |                                    Definition                                         |
|-----------------------|--------------------------------------------------------------------------------------------|
| dateAdded             | When the trailer was added to the Mezzmo Trailer Checker database                          |
| mgofile_title         | The Mezzmo movie title associated with this trailer                                        |
| mgofile_file          | The Mezzmo file name for the movie this trailer is associated with                         |
| extras_ID             | The trailer order number for this movie                                                    |
| extras_FileID		| The Mezzmo file number which corresponds to the movie this trailer is associated with      |
| extras_TypeUID        | Mezzmo number which corresponds to the trailer format                                      |
| extras_file           | The Mezzmo file name for this trailer                                                      |
| mgofile_lock          | Mezzmo lock value for this movie 0 = unlocked 1 = locked                                   |
| lastchecked		| Last time this trailer was checked or the associated data was updated                      |
| tr_resol              | Trailer resolution:  360, 480, 720 or 1080P                                                |
| tr_size               | Trailer file size in bytes                                                                 |
| trStatus		| Current status of the trailer in the Checker Database.  See below                          |
| trDuration		| Length of trailer in seconds                                                               |
| var1                  | Local trailer frame rate.  NULL for You Tube trailers                                      |
| var2                  | Future use                                                                                 |
| var3                  | Future use                                                                                 |
| var4                  | Future use                                                                                 |
| IMDB_ID               | IMDB movie number for trailer                                                              |
| TheTVDB_ID            | Future use                                                                                 |
| TheMovieDB_ID         | Future use                                                                                 |

<br>

|    trStatus  |         Definition                    |
|--------------|---------------------------------------|
| Yes          | Good trailer                          |
| Bad          | YouTube trailer cannot be downloaded  |
| Long         | Trailer exceeds maximum duration      |
| Invalid      | Trailer has invalid name              |
| Missing      | Trailer file missing                  |


<br>

**mHistory table** <br>
 
|     Field Name        |                                     Definition                                             |
|-----------------------|--------------------------------------------------------------------------------------------|
| dateAdded             | When the trailer was added to the Mezzmo Trailer Checker database                          |
| mgofile_title         | The Mezzmo movie title associated with this trailer                                        |
| mgofile_file          | The Mezzmo file name for the movie this trailer is associated with                         |
| extras_ID             | The trailer order number for this movie                                                    |
| extras_FileID		| The Mezzmo file number which corresponds to the movie this trailer is associated with      |
| extras_TypeUID        | Mezzmo number which corresponds to the trailer format                                      |
| extras_file           | The Mezzmo file name for this trailer                                                      |
| mgofile_lock          | Mezzmo lock value for this movie 0 = unlocked 1 = locked                                   |
| tr_res                | Trailer resolution:  360, 480, 720 or 1080P                                                |
| tr_size               | Trailer file size in bytes                                                                 |
| newfile               | Downloaded You Tube trailer name without path                                              |
| lastchecked		| Last time this trailer was checked or the associated data was updated                      |
| trStatus		| This will generally be blank since status is updated after the mTrailer table is updated   |
| trDuration		| Length of trailer in seconds                                                               |
| var1                  | Future use                                                                                 |
| var2                  | Future use                                                                                 |
| var3                  | Future use                                                                                 |
| var4                  | Future use                                                                                 |
| IMDB_ID               | IMDB movie number for trailer                                                              |
| TheTVDB_ID            | Future use                                                                                 |
| TheMovieDB_ID         | Future use                                                                                 |

<br>

**no trailer report** <br>
 
|     Field Name        |                                     Definition                                             |
|-----------------------|--------------------------------------------------------------------------------------------|
| extras_FileID		| The Mezzmo file number which corresponds to the movie with no trailer                      |
| mgofile_title         | The Mezzmo movie title with no trailer                                                     |
| mgofile_file          | The Mezzmo file name for the movie no trailer                                              |


<br>
<br>
<br>
<br>