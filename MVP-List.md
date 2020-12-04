SlapCloud, a SoundCloud clone, is a music sharing website where users can upload, promote, and share audio files.

### 1. Hosting on Heroku (11/30/2020, 1 day)

### 2. New account creation, login, and guest/demo login (12/01/2020, 2 days)
+ Users can sign up, sign in, log out
+ Users can use a demo login to try the site
+ Users can't use certain features without logging in (upload music, like/comment/share)

### 3. Slaps, Albums/EPs, and Playlists (12/03/2020, 2 days)
+ Logged in users can upload slaps (sound files) with title/description
  + Slaps can be uploaded in quantities greater than one to create albums/EPs
+ Logged in users can edit existing slaps/albums/EPs
+ Logged in users can create playlists

### 4. Likes, Comments, Reposts/Shares, and Add to Playlist (12/05/2020, 2 days)
+ Logged in users can 'like' and 'comment' on a slap
  +Comments should have a timestamp based on when the comment was posted in relation to the song.
+ Logged in users can 'repost' and 'share' slaps
+ The like count and comments are displayed for each slap/album/EP/playlist
+ Logged in users can add songs to their playlists

### 5. Music Player Footer Bar (12/07/2020, 2 days)
+ Should always be at the foot of the webpage, 
+ Users should have a tracklist of what's queued before and after
+ Users should have access to traditional music player controls (rewind, start, fast-forward, volume control)
+ Users should be able to like, comment, repost/share, and add to playlist from the footer player
+ Users should be able to navigate to the page of the song or artist

### 6. Dashboard and Profile (12/09/2020, 1 day)
+ Users should be able to display, edit, and remove personal information (profile picture, background, location, etc.)
+ Users have a public profile of their own songs/albums/tracklists and shared songs from other users
  + Profile will have subsections for slaps, albums, playlists, and activities
+ Users can access the profiles of other users and view ^ information
+ Dashboard/profile information should be rendered in chunks (infinite scroll so long as more user content is available)

### 7. Search and Follow Users (12/10/2020, 1 day)
+ Users can search for other users through text to see that user's profile
+ Logged in users can follow other users

### 8. Production README (12/11/2020, 0.5 days)

-- EXTRA --
 
### 9. Stream
+ Logged in users can see a stream of activity of followed users ordered by recency
+ The page should have an endless scroll so long as there is followed user activity