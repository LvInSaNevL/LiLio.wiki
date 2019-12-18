      | |      (_)    | |      (_)     ___   
      | |__    | |    | |__    | |    / _ \  
      |____|  _|_|_   |____|  _|_|_   \___/  
    _|"""""|_|"""""|_|"""""|_|"""""|_|"""""| 
    "`-0-0-'"`-0-0-'"`-0-0-'"`-0-0-'"`-0-0-' 


This wiki page is a high level view of the market, if you would like more information about the market and how it works, please checkout [the wiki for the market itself](https://github.com/LvInSaNevL/LiLio_market/wiki).

## Current platforms on the marketplace

| Program          | Platform           | Added      |
|  :-------------: |:-----------------: | :---------:|
| Stadia           | Web                | 2019-12-07 | 
| Disney+          | Web                | 2019-12-07 |
| Jump Gaming      | Web                | 2019-12-13 |
| Netflix          | Web                | 2019-12-07 | 
| Plex             | Web                | 2019-12-07 |
| Prime Video      | Web                | 2019-12-07 |
| Twitch           | Web                | 2019-12-07 |
| Vortex           | Web                | 2019-12-13 |
| YouTube          | Web                | 2019-12-07 |

### Contributing to the marketplace

1. File an issue on this repository to notify others on the app you are working on. This is so multiple people don't work on it at the same time.
2. Fork the repository, and add your changes. Please verify that your change complies with our style guidelines
    1. Create your program manifest in a standard JSON style. Your manifest must be added to the expanded and minified JSON files in their respective format
    2. Add your program to the chart on this markdown file. 
    3. Add your program icon to the `icons` file with the name of the icon matching your programs `class`.
3. Send a pull request.

### Style guidelines

```
{
    "name": "Stadia",
    "class": "stadia",
    "target": "web",
    "desc": "Push the envelope of gaming with Stadia.",
    "developer": "Google",
    "added": "2019-12-07",
    "changed": "2019-12-07",
    "file": "https://stadia.google.com/"
}
```

* `"name": "Stadia"` - The name class contains the human readable, or actual, name of the program.
* `"class": "stadia"` - A single word, lowercase UTF-8 word. When you upload your program icon, it must also be title this, for example Stadia's icon is `stadia.png`.
* `"target": "web"` - The target for your program. Your options are `web` and `desktop`.
* `"desc": "..."` - A simple sentance or two to explain what the program is.
* `"developer": "Google"` - Who is the primary developer or owner of the platform.
* `"added": "2018-12-07"` - This is the date that the progam was initally added to the marketplace, in ISO 8601 format. This should not change.
* `"changed": "2018-12-07"` - This is the date that the programs manifest was last changed or updated, in ISO 8601 format. 
* `"file": "..."` - If your program is a web based app, this will be a https URL. If it is a desktop platform, it will just be the path to the program.


## Talk to us
We want to make the LiLio's community a welcome place for gamers, developers, hackers, and everyone who makes LiLio an amazing. At the following places you can find users and LiLio team members who are excited to help you with any issues or questions you may have.
* [Discord](https://discord.gg/kDXvKex) - This is probably the fastest way to get help for both hardware and software, plus this is the home base for the entire LiLio community!
* [Github Issues](https://github.com/LvInSaNevL/LiLio/issues) - While Github Issues are a place for hardware issues, this method usually tends to get responses from more software minded people, but it *is* free to submit a question!
* [Email](mailto:mattwollam@gmail.com?subject=Issues%20with%20LiLio%20-%20[Please%20include%20either%20Hardware%20or%20Software]) - This is a direct line to the staff on the LiLio team, while this is a slower method but we do our best to help you a quick as we can!