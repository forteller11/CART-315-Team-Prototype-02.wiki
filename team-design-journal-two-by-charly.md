<br>
<h4 align="center">team design journal two</h4>
<h6 align="right"> by charly</h6>
<div align="center">___</div> 

#### situating our prototype relative to other cooking games and the cooking game genre
This week we thought cooking would be a perfect theme to further explore Nat’s item combination mechanic. In traditional cooking games, you have to fulfill specific orders of customers. Skill expression in these games is found in player’s ability to multi-task and plan: planning out the efficient preparation and cooking of multiple dishes so that they are ready in the shortest amount of time possible; and making sure to keep track of the states of ingredients so that they’re available at the right time in order to make sure things don’t burn and that the queue of cooking ingredients isn’t bottle-necked by a single backed-up station (you try to make sure everything is happening as asynchronously as possible).

From a more design-oriented look at what players are doing and thinking about (the verbs of a game), it becomes clear that our prototype is a cooking game from an aesthetics perspective only --- it has little systemic or design similarities with the genre itself. The idea for our game is about presenting players with random food items, and then asking them to produce the best dish possible. In this sense, our prototype isn’t really a simulator of what it’s like to work in a high pressure kitchen environment and fulfill orders. Instead, it’s more a simulation of what it would be like to be on Iron Chef, or what it’s like to be at home trying to figure out what random bits of food you can cobble together after weeks of not going out for groceries and do the best with what you got in the pantry. The idea is more about using intuitions about what tastes good and your creativity rather than satisfying orders in a timely manner through efficient planning and multi-tasking.


#### what are the important elements in our conception of a cooking game
In order to encourage and promote this creativity it’s crucial to have scoring and feedback systems which reward creativity while being punitive enough to force players to continue to think about combinations and not literally throw things together. Unfortunately, due to time restraints and a lack of emphasis on one of the most important parts of the prototype, our scoring system ended up failing in all these respects. The scoring system was effectively a giant state machine with hard-coded food-combos. There were no combinations which made you lose score, which meant that if players ever learned the system they would realize that the optimal strategy would be to mindlessly stack as many ingredients as possible on to a plate… removing all meaningful choice in the game. Even if there were punitive or bad combinations, because these combinations would still be hard-coded the game would become less an exercise in creativity and more an exercise in discovering combinations that the designers placed there, making it more similar to games like [Little Alchemy](https://littlealchemy2.com/) or other element-combining games, which is already a heavily explored design space.

Another thing we ended up doing poorly was feedback, you can have the most intelligent or realistic scoring system, but if it’s a black box, then it will still fail to encourage desirable play.

#### post-play test
I wasn’t able to attend the playtest due to a cold, but from what I gathered from my groupmates’ notes, playtests with my roomates, and my own observations I think I can comfortably say the our prototype failed to successfully explore the design space of an Iron Chef esque cooking game. It seemed that people enjoyed the feel of the physics and the motion of picking up and dropping food, and they liked the food assets. Nevertheless, the core elements of the design (scoring and feedback systems) were fundamentally broken or lacking. Some playtesters suggested adding a cooking mechanic and being able to choose what items to cook, but I think this is because of an aesthetic association with traditional cooking games. 

#### where we could take this game
If we were to pursue this prototype (given infinite temporal resources) we should probably commit hard on the Iron Chef theme, considering that is what is novel about this game.
###### cooking system
If we were to introduce a cooking system, food should probably cook quickly (or instantaneously) and spoil or burn slowly (if at all). This is because this prototype is not about managing multiple tasks (different states of cookedness), it is about being resourceful and creative. Therefore any cooking system should not need to be micro-managed, but should instead be focused on changing the nature (taste, aesthetic, texture...) of a given food, giving players more combinatoric possibilities and opportunity for creativity.

###### scoring system
I think the scoring system would have to be based on more general principles of what tastes, textures, and aesthetics work well together in respect to food --- perhaps we could read articles on food science or psychology which might offer us general patterns which could be translated programmatically into a scoring system. Maybe we could specify what different levels of carbs, vegis, and proteins work well together, or what different levels of sweetness, saltiness, bitterness… complement each other. The bottom line is that these properties’ desirable combinations would not be quantized and hand picked by designers, instead there would be desirability _spaces_ which would contain many axis’ and could be explored and optimized in many ways by players. 

###### adding narrative elements
To encourage players to approach meals in this game creatively, there should probably be different judges every round with apparent bias’ towards particular tastes, textures or aesthetics… encouraging players to attempt different types of meals every round. I’m not exactly sure how feedback would work in this more complicated system, I think some procedural judge response system would have to be introduced to give players colourful insights as to why scores and judgement were the way they were. 

###### in conclusion
I think this design space has potential, especially with a light hearted cutesy aesthetic and juice, but would require a lot more iteration to explore meaningfully.
