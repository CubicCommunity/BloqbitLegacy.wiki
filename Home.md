# <img src="https://raw.githubusercontent.com/CubicCommunity/Bloqbit/refs/heads/public/icon.ico" width="25" alt="Logo" /> Bloqbit
Need it? Got it.

> [<img alt="Latest Version" src="https://img.shields.io/github/v/release/CubicCommunity/Bloqbit?include_prereleases&sort=semver&display_name=release&style=for-the-badge&logo=github&logoColor=ffffff&label=Version">](../../Bloqbit/releases/)    [<img alt="Code License" src="https://img.shields.io/github/license/CubicCommunity/Bloqbit?style=for-the-badge&logo=gnu&logoColor=ffffff&label=License">](../../Bloqbit/blob/public/LICENSE.md)
>
> [<img alt="Discord" src="https://img.shields.io/discord/460081436637134859?style=for-the-badge&logo=discord&logoColor=ffffff">
](https://dsc.gg/cubic)

---

### Getting Started

Bloqbit is a powerful, open-source multipurpose Discord bot. From games to community management, Bloqbit aims to fulfill as many of your needs as possible.

---

### Fetching

1. Install **[node.js](https://nodejs.org/en/download) `v21`+**

2. Clone the repository
```bash
git clone https://github.com/CubicCommunity/Bloqbit.git
cd Bloqbit
```

3. Install dependencies
```bash
npm install
```

4. Define environment variables
You can do this by creating a `.env` file in the root folder of the program.

| Variable              | Description                                                       | Required  |
|:---------------------:|-------------------------------------------------------------------|:---------:|
| **`MAIN_TOKEN`**      | Token for the bot of the Discord application you will utilize.    | **`Yes`** |
| **`MAIN_LOG_WH`**     | URL for the webhook used to log important bot events.             | **`Yes`** |
| **`MONGO_URI`**       | URI to access your [MongoDB](https://www.mongodb.com/) database.  | **`Yes`** |
| `MAIN_SECRET`         | The application's secret.                                         | `No`      |
| `AI_TOKEN`            | [Groqcloud](https://www.groq.com/groqcloud/) API token.           | `No`      |

> [!NOTE]
> Some variables have a testing counterpart, where they access a dummy model just for testing.
>
> | Variable                | Tests For             |
> |:-----------------------:|:---------------------:|
> | `TEST_TOKEN`            | `MAIN_TOKEN`          |
> | `TEST_LOG_WH`           | `MAIN_LOG_WH`         |
> | *`TEST_SECRET`*         | *`MAIN_SECRET`*       |

5. Start the program
```bash
npm start
```

---

### Deployment
###### Set up your own server instance of Bloqbit!
**[🔌 Get the eggs](https://www.github.com/CubicCommunity/bloqbit-eggs/)**

### Changelog
###### What's new?!
**[📜 View the latest updates and patches](../../Bloqbit/blob/public/changelog.md)**

### Issues
###### What's wrong?!
**[⚠️ Report a problem with the bot](../../Bloqbit/issues/)**

---

### Developers
###### This program is developed and maintained by **[Cubic Studios](https://www.cubicstudios.xyz/)**, and members and collaborators of the [<img src="https://i.imgur.com/aHMYUwn.png" width="15" alt="Bloqbit logo" /> Bloqbit](https://bloqbit.cubicstudios.xyz/) team.