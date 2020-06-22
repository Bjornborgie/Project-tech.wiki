## Theory progressive enhancement

The idea about progressive enhancement has been around since 2003, but still, now the term is often be misunderstood. (Shopify, 2017). Progressive enhancement is a development approach in which you decide what the baseline of support is and you built experience on top of that (Silver, 2018). 

A good metaphor of progressive enhancement is a cake, the HTML is the structure of the cake itself. HTML would work on any device and browser. CSS is the icing on the cake, it makes the cake look nicer and taste better. JavaScript is the topping and accessories on the cake, it can change the cake his function of a cake, a simple birthday cake can become a wedding cake because of the accessories (Shopify, 2017).


![First cake layer](https://cdn.shopify.com/s/files/1/0533/2089/files/partners_blog_progressive_enhancement_html.png?format=webp&v=1487158547)

![Second-cake-layer](https://cdn.shopify.com/s/files/1/0533/2089/files/partners_blog_progressive_enhancement_css.png?format=webp&v=1487158596)

![Third cake layer](https://cdn.shopify.com/s/files/1/0533/2089/files/partners_blog_progressive_enhancement_javascript.png?format=webp&v=1487158840)
(Shopify, 2017).

For example, when we develop a website we set the baseline at all browsers, some browsers don’t support JavaScript and advanced CSS. We make a really basic experience for these websites with HTML and basic CSS. With feature detection, it is possible to see if a browser is able to support the richer experience or not, if not the feature detection out scoped the more advanced CSS and JavaScript (Fronteers, 2015).

### Core principles progressive enhancement
* Basic content should be accessible to all web browsers and devices
* Basic functionality should be accessible to all web browsers and devices
* Sparse, semantic markup contains all content
* No inline CSS
* Enhanced behavior is provided by unobtrusive, externally linked JavaScript
* End-user web browser preferences are respected (freeCodeCamp.org, 2018)


### graceful degradation
Another development strategy is graceful degradation, this is built the best possible experience first and after that try to make the content available for as many devices as possible. Progressive enhancement is far more popular because with this strategy the most users will be able to use your website. Other arguments for progressive enhancement are better for accessibility and performance. (Abati, 2019)

### Why progressive enhancement?
With this development strategy, all users can enter your website and make use of it, it gives your website a basic user experience across all devices which makes it more stable. Other arguments for progressive enhancement are better for accessibility and performance. (freeCodeCamp.org, 2018)


## Code plan

Before I started to build my application I made a code plan on how to use progressive enhancement in my project. Once I knew which elements I needed it was easier to actually use this strategy in my project. I sketched some important pages I needed for my feature, keeping in mind that the user has to be able to use the application no matter he has JavaScript on or not. 


### detail page of another user and it's a match
There are two important features on the page, the like button, and the slider.

#### like button
The like button is a submit button, it passes data to the serverside JavaScript. a button is without HTML able to do that. When there is CSS available you can give it a nice color and font. But it becomes really interesting when you have a match. When there is no Javascript available it will lead you to a separate match page rendered by the serverside JavaScript. But when there is JavaScript available you can do a nice page transition so it enriches the experience. Without client-side JavaScript, this feature works fine, the user can still like someone and get matches. But when he has CSS and JavaScript on his experience will be enriched by nice visuals and animations.

#### Slider 
Without CSS or JavaScript, the slider is an unordered list of images. But when CSS comes available there is a slider made by flexbox and overflow-x. The use can slide through all the images. WitH JavaScript available, he has some buttons where he can click on and can go to the next slide. There are also some dots that indicate which slide you are currently on and by clicking on one of them you go to that specific slide. 

![other-user-detail](https://user-images.githubusercontent.com/63642277/85234449-b60b7480-b40d-11ea-9f4b-02512d52e715.jpg)

![matchplan](https://user-images.githubusercontent.com/63642277/85234761-0c79b280-b410-11ea-9ef0-62f379b4be35.jpg)

#### HTML
![](https://raw.githubusercontent.com/Bjornborgie/Project-tech/master/foto's-front-end/Screenshot%202020-06-22%20at%2020.51.13.png)

#### HTML +CSS 

![](http://bjornkouw.nl/img/screencapture-localhost-3000-profile-detail-ejs-5ed01724b0abe1e3d280778d-2020-06-22-20_36_56.png)

#### HTML + CSS +JS

![](https://raw.githubusercontent.com/Bjornborgie/Project-tech/master/foto's-front-end/screencapture-localhost-3000-profile-detail-ejs-5ed01724b0abe1e3d280778d-2020-06-22-20_34_31.png)

### Sources

Silver, A. (2018, 25 april). Progressive enhancement explained simply - Adam Silver. Geraadpleegd op 7 mei 2020, van https://medium.com/@adambsilver/progressive-enhancement-explained-simply-32dd1dc9e064

Shopify. (2017, 15 februari). What is Progressive Enhancement and Why Should You Care? Geraadpleegd op 6 mei 2020, van https://www.shopify.com/partners/blog/what-is-progressive-enhancement-and-why-should-you-care

Fronteers. (2015, 8 mei). Ontwikkelen met progressive enhancement · Fronteers. Geraadpleegd op 7 mei 2020, van https://fronteers.nl/blog/2015/05/ontwikkelen-met-progressive-enhancement

Abati, A. (2019, 11 oktober). A quick introduction to progressive enhancement. Geraadpleegd op 21 juli 2020, van https://blog.logrocket.com/a-quick-introduction-to-progressive-enhancement/

freeCodeCamp.org. (2018, 7 november). What is Progressive Enhancement, and why it matters. Geraadpleegd op 21 juli 2020, van https://www.freecodecamp.org/news/what-is-progressive-enhancement-and-why-it-matters-e80c7aaf834a/



