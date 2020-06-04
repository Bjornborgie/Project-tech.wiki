Linter is a tool that programmatically scans your code with the goal of finding issues that can lead to bugs or inconsistencies. the linter gives you an indicator that something is not correct or not optimal before running your code  Co helps you with the following things before your code will be used in practice or your supervisor will review your code (Freecodecamp, 2020):

* Flagging bugs
* Warning screens when your code is not intuitive
* Suggestions for best practices
* Keeping track of todo’s and fixme’s
* Keeping a consistent code style

Linting works by static analyses that mean the software run through your code without executing it.


### Code styles and linters

Developers Have countless hours developers have discussed where to use brackets, use single or double quotes for a string and how many spaces you have to type. It doesn’t matter which option you chose as long it used consistently all over the code. When you use a code style consistent it will improve readability and it will reduce development time. Javascript is a more forgiving language than Java or Python, more things are accepted so code style is more urgent for JavaScript.  When you use the other code style than it is accepted the linter will give the user an error or a warning. (Meteor, 2018)

### What is a programming style guide? 

Globally speaking is a programming style guide a written document containing a set of rules or guidelines designed around a specific language. A style guide is made with the goal that the written code looks like it is written by one person, you won’t have to think how to name a variable and when code is consistent the change for bugs is far less. (Nice, 2019)

Code style guides are like visual style guides living documents. Everybody in the company should follow the style guide but nothing is set in stone, if rule doesn’t work it be discussed if it needs to be changed.(Nice, 2019)

Most of the things you do with the code or have an influence on the code should be written in the style guide. Things that have influence on the code are for example code comments and folder structure.(Nice, 2019) 

### How to make a programming style guide? 

A good start is to explore the current landscape is so you don’t reinvent the wheel. There are some frequently used style guides for Javascript such as Airbnb style guide for JavaScript and Google. At this moment I knew I didn’t want to write a code style guide from scratch. 


### Common tools

The most common linter in the field is ESlinter, it is used by many companies together with the Airbnb style guide (Meteor, 2018). Also a lot of used linters are JSHint and JSLint. The downside of these lines is that they are not much compatible in comparison with ESlint. (Gomakethings, 2018). ESlint comes with a default style guide, it is really basically made for developers who don’t care about style. Other frequently used style guides are the Airbnb style guide, Google-style guide, and a style guide called Standard. (“Linting ES2015+ — ESLint with StyleGuides: Google, Airbnb, Common”, 2018). Another frequently used package is prettier, it is a code style formatter, it enforces a style and reprinting it with its own set of rules. (NPM, 2020)

### Husky

When you are working in a team you have to prevent that bad code will be committed to your repo. Unfortunately, we see that a lot of developers don’t use their linter before they commit their work. A solution for this problem is the NPM package Husky. When you type in the command `npm commit -m` it will run Js hint first. If Js hint gives a warning the code won’t be published. I will remember this package if we gonna work in a team! (Huang, 2015)


### How can I integrate these tools and my choice

A consistent code style is important, that’s why I want to use ESlint, I chose ESlint because of the freedom it provides. If I don’t like a set of rules inside the library I can easily change them. I was doubting between to use Standard.JS instead of ESlint. At first sight I liked standard because it is a linter, style guide, and code formatter all in one. But the downside about the standard is that I can’t change anything because of there philosophy that there are more important things to solve. I highly disagree about that because they are basically saying we decide which rules you have to follow (Standard.js, z.d.). I will go for the ESlint with the Airbnb style-guide, the Airbnb style-guide looks the most how I write JavaScript today and is really flexible in comparison with the Google style-guide. The Google style-guide lacks React support for example and if I choose to built another project in React it would not be possible with the Google style guide. I think you don't choose a style guide for one individual project, but for all your projects.


### Difference between syntax and stylistic errors

With a syntax error your code wouldn’t run, you will get an error. You have written code which the machine doesn’t understand. But when you make a stylistic error the machine can understand what you intended but you as a company have decided to write that code in a different way. (Capita, 2016)


### Editor config file

The biggest advantage of an EditorConfig that it is not dependant on code editors of Ide’s, you define text editor plugins and code style-guides in a document.



# Sources
Capita. (2016, 1 december). Stylistic errors vs linguistic errors – how a style guide can help. Geraadpleegd op 21 mei 2020, van https://www.capitatranslationinterpreting.com/stylistic-errors-vs-linguistic-errors-how-a-style-guide-can-help/


Freecodecamp. (2020, 3 mei). What is linting and how can it save you time? Geraadpleegd op 21 mei 2020, van https://www.freecodecamp.org/news/what-is-linting-and-how-can-it-save-you-time/


Gomakethings. (2018, 28 september). JavaScript Linters. Geraadpleegd op 21 mei 2020, van https://gomakethings.com/javascript-linters/


Linting ES2015+ — ESLint with StyleGuides: Google, AirBnB, Common. (2018, 19 juni). Geraadpleegd op 21 mei 2020, van https://medium.com/@uistephen/style-guides-for-linting-ecmascript-2015-eslint-common-google-airbnb-6c25fd3dff0


Meteor. (2018, 4 september). Code Style. Geraadpleegd op 21 mei 2020, van https://guide.meteor.com/code-style.html#easy-to-read


NPM. (2020, 21 april). Npm: prettier. Geraadpleegd op 21 mei 2020, van https://www.npmjs.com/package/prettier


Standard.js. (z.d.). I-disagree-with-rule-x-can-you-change-it. Geraadpleegd op 21 mei 2020, van https://standardjs.com/index.html#i-disagree-with-rule-x-can-you-change-it

Nice, B. (2019, 25 juli). What is a Programming Style Guide and why should you care. Geraadpleegd op 3 juli 2020, van https://medium.com/level-up-web/what-is-a-programming-style-guide-and-why-should-you-care-9019e51bb7ad

Huang, Y. (2015, 12 september). Prevent bad git commits and pushes with Husky | Pentacode. Geraadpleegd op 4 mei 2020, van https://www.penta-code.com/prevent-bad-git-commits-and-pushes-with-husky/
