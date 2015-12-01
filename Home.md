Welcome to the websocket03 wiki!

The idea behind this server is to keep a football league (european soccer) up to date. Not the big leagues like La Liga, Premier League or Bundesliga, they have their journalists keeping the table up to date with much more stats than you can think of. But the local league which does not get the media attention but may still be of some interest.

The server works with https://github.com/kometen/websocket-client and I develop both in tandem. The server is very basic atm. It can add goals, update points but not much more.

The interaction with the database is also very rudimentary, each updates makes it's own connection, makes it's query or update, and then closes the connection.

When the basic flow is in place I will change some of the database calls to prepared statements, bundle some updates into transactions, remove redundant calls if any, simply pick the low hanging fruits. And a connection pool.

No administrative interface is in place. All changes are handled in sublime text 3 and pasted into the psql command line interface. This will be the second task I'll undertake when I have added the database changes.

When teams and matches can be added and deleted the third task is to make it connect to a league of your choice. This may require some changes to the basic logic. I don't know atm.

I'm not a webdesigner so the client could need a helping hand.

I'm using xcode on my macbook pro and the server also compiles on FreeBSD 10.2 release using the clang compiler. It requires boost (websocketpp dependency) and pqxx C++ driver. So it should compile on Linux as well as long as websocketpp, boost and pqxx is installed.