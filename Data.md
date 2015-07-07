### # Data format
The data was extracted from Spotify.com using their API (spotipy).  It was stored in a single json object as a dictionary indexed by artist ID containing dictionaries of their top songs, albums, and the url of the artist image?  For example,

    {"19eLuQmk9aCobbVDHc6eek": 
        {"toptracks": 
            ["What A Wonderful World", "Dream A Little Dream Of Me", "La Vie En Rose - Single Version"],
         "albums": ["By Popular Demand", "Musical Moments to Remember: Louis Armstrong in Musical & Film (2015 Digital Remaster)", "In Person"], 
         "img": "https://i.scdn.co/image/7e61be280d4f457b89d563be6b2a11e8ef9e67f3"}, 
    "3fMbdgg4jU18AjLCKBhRSm": 
        {"toptracks": 
            ["Billie Jean - Single Version", "Love Never Felt so Good", "Love Never Felt so Good"], 
         "albums": ["XSCAPE", "XSCAPE - Track by Track Commentary", "Michael", "Invincible", "Invincible", "BLOOD ON THE DANCE FLOOR/ HIStory In The Mix", "BLOOD ON THE DANCE FLOOR/ HIStory In The Mix"],
         "img": "https://i.scdn.co/image/738650ce127e119788a7bca020fbd054b5aa57b5"}}

### # Accessing the data
The data needs to be accessed somehow

    CODE EXAMPLE