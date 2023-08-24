## 🎛️ Setting up enviroment
**1. You need to download this tool below (some is optional):**
> * Node.js Version 16.6.0+ [Download](https://nodejs.org/en/download/)
> * Discord Bot Token [Guide](https://discordjs.guide/preparations/setting-up-a-bot-application.html#creating-your-bot)
> * LavaLink [Guide](https://github.com/freyacodes/lavalink)
> * Git [Download](https://git-scm.com/downloads)
> * MongoDB [Download](https://www.mongodb.com/try/download/community) (Optional)
> * MySQL [Download](https://dev.mysql.com/downloads/mysql/) (Optional)

**2. Next, you need to register a database (If you don't want to use connection db or already have installed MongoDB or MySQL above, skip this step)**
> * If you want to use MongoDB, register this page [512mb]: https://www.mongodb.com/cloud/atlas/register
> * If you want to use MySQL, you can check this free register [5mb]: https://www.freemysqlhosting.net

## 💾 Database (If you nether use MongoDB nor MySQL, skip this step)
#### 🍃 MongoDB
**-------------------- Local --------------------**
> * After you install `MongoDB`, open `MongoDBCompass`
> * Click on `Save and Connect`
> * Give it a name
> * After that, you copy the connection string (you will need this later)

**-------------------- MongoDB Atlas --------------------**
> * After done every register, go to `network access`
> * Click `Add IP address`
> * In `Access List Entry` field, add this IP address `0.0.0.0/0` (This will allow connect to every devices. If you don't want, you can skip this step or add your devices IP)
> * After that, click on Save
> * Then, click back to `Overview`
> * Now, click on `Connect` button
> * In here, click on `Drivers` button
> * Scroll down and copy the connection string (Note: Replace `<password>` with your user password, do not include `<>`)
> * After you copy the connection string, save it for later. You will need this later

#### 🐬 MySQL
**-------------------- Local --------------------**
> * After you install `MySQL`, go to cmd
> * Type: `mysql -u root -p`
> * Type your password
> * After that, use this command to create your database: `CREATE DATABASE <your_db_name>;` (Note: Replace `<your_db_name>` with your name whatever you want, do not include `<>`)
> * Then, save the db name for use later

**-------------------- www.freemysqlhosting.net --------------------**
> * After done every register, go to `MySQL Hosting`
> * Follow their introduction and click `Complete my registration`
> * Click `Start new database` (This will take a while for their setting up)
> * If you follow correctly, they will send your email with their credentials
> * Save that for later use.

## 🛠️ Download bot source code, config and run bot
1. Open cmd
2. Type all this command:
```
git clone https://github.com/RainyXeon/ByteBlaze
cd ByteBlaze
```
3. Now, config the `application.yml` file below:
<details><summary>Click here to see full file</summary>
<p>

```yaml
# Cylane config file via .yaml
# Version 3.0
# You can use ${} to pass an enviroment varible from .env file
# Eg:
# something: ${DATA}

bot:
  TOKEN: Your token
  EMBED_COLOR: "#2b2d31"
  OWNER_ID: "Your id"
  LANGUAGE: en # You can set it to vi, en, th,...
  LIMIT_TRACK: 50 # The number of tracks you want to limit
  LIMIT_PLAYLIST: 20 # The number of playlist you want to limit

lavalink:
  SPOTIFY:
    # Your spotify id and secret, you can get it from here: https://developer.spotify.com/
    # If you don't have or don't want, you can disable it
    enable: false
    id: a98a98s9a89as98a9s8a98
    secret: a98a98s9a89as98a9s8a98

  DEFAULT: ["yorushika", "yoasobi", "tuyu", "hinkik"]

  NP_REALTIME: false # Enable this if you want to use realtime duation in nowplaying command

  LEAVE_TIMEOUT: 100 # The number of leave time you want

  # You can add more lavalink server!
  NODES:
    [
      {
        url: "localhost:2333",
        name: "Lavalink_Server",
        auth: "youshallnotpass",
        secure: false,
      },
    ]
  SHOUKAKU_OPTIONS:
    {
      moveOnDisconnect: true,
      resumable: true,
      resumableTimeout: 600,
      reconnectTries: Infinity,
      restTimeout: 3000,
    }

features:
  DATABASE:
    # Note: You can't enable all or 2 databases. It will return to JSON database
    JSON:
      # If you nether use MongoDB nor MySQL, you need to enable this
      enable: true
      path: "./cylane.database.json"
    MONGO_DB:
      enable: false
      # Your mongo_uri
      uri: mongodb://127.0.0.1:27017/dreamvast
    MYSQL:
      # Your mysql credentails
      # Local db will config like this:
      enable: false
      host: "localhost"
      user: "root"
      password: "your_password"
      database: "your_db_name"

  MESSAGE_CONTENT:
    enable: true # Please enable `message_content` before use this features
    prefix: "d!" # The prefix you want

  AUTO_DEPLOY: true
  AUTO_REMOVE_DUPLICATE: true
  AUTOFIX_LAVALINK: true # Fix the lavalink server when the current is down

  ALIVE_SERVER:
    enable: false
    port: 3000

  WEBSOCKET:
    enable: false
    port: 8080
    auth: false
    trusted: ["http://localhost:3000"]

  # Your id or friend id (disable global command)
  DEV_ID: []
```

If you want to use environment variables from `.env` file, you can use the `${}` in `application.yml` file.

Examples:

```env
NODE_AUTH=foo
```

```yaml
bar: ${NODE_AUTH}
```

 Output: { bar: foo }

</p>
</details>

4. After that, save your `application.yml` in your bot source dir
5. Now, type `Start.bat` or `./Start.bat` to run your bot
