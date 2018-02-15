# Deca Rate Limiting

In a nutshell, Deca restricts the number of requests you can make to their servers in any 5 minute period.

If you get rate limited, MuleQueue will pause and wait for it to expire. Then it will resume the queue automatically.

While you are rate limited do *not* try to connect to the game. This will reset the 5-minute block!

The current rate limit for all Muledump and in-game requests is **60 requests per 5 minutes**. 

Accessing the game main menu / char select screen counts for several requests.