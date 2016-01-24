

Cucumberish provides a native Objective-C API to implement steps defined in [Gherkin](https://github.com/Ahmed-Ali/Cucumberish/wiki/Gherkin) language.

Beside the basic features of the Gherkin language, Cucumberish also provide the [Hooks](https://github.com/Ahmed-Ali/Cucumberish/wiki/Hooks) implementation with a native API.



Why the name Cucumberish?

[Cucumber](https://cucumber.io) guys are the first to introduce Gherkin language and this kind of automated test methodology.

However, all the previous attempts to bring Gherkin into iOS was done by using original Ruby implementation of Cucumber and then introduce intermediate layers to do the bridge between iOS and Ruby. 

*Which for me personally was not the best way to do it at all. It requires you as an iOS developer to care about some other Ruby dependencies, and also the step implementations is a complete Ruby thing.*

Since **Cucumberish** is using the same [Feature](https://github.com/Ahmed-Ali/Cucumberish/wiki/Feature) definition language as Cucumber, but its implementation is not Ruby at all, thus it is named *Cucumber***ish**