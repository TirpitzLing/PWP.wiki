# Analysis and reflection

### Anqi Zhou

---

## Future Work

Explain how you would improve your RESTful API and your client application. Try to develop the ideas, and explain why each improvement is needed

---

**API**

I would like to expand the contents of the API. In our initial design, there were more functionalities which was given up due to limited time and energy. For example:

- table `user_ingredient_preferences`: helps to recommend recipes which better suits users' taste
- table `meal_plans`: helps users to track their diet
- table `user/diet`: helps to fit the recommendation into users' diet plan.

I would also like to improve the API by introducing hypermedia features. We didn't implement it due to lack of time. But also, I myself still don't totally get this idea. Hopefully I'll understand deeply later.

**Client**

There are many functions waiting to be implemented in this client. For example: 
- Instead of storing the following a recipe to cook locally, record it in the database, so users can access their cooking data anywhere.
- A natural functionality, querying recipes by key words was not implemented
- Recipe image upload functionality. We were not able to implement it due to time limit.

---

## Lessons learnt

Discuss in this section the things that you would have done differently if you started the project after this course ends.

---

- Linter tool: I rarely use these tools before, but now I understand they are great help during sustainable development. Next time I would start using them at the very beginning.
- Unit test: I'm not used to write test code, but this course shows me its necessity. Still, our client code does not include unit tests. We would have assigned more time on it to make the client development more professional.
- Stantardalized development: Graduated with a CS degree, I was not specifically trained for software engineering. Rules and principles to follow in development seems troublesome, but it turns out to facilitate development and communication greatly. Our project started messy but ended well.
- Communication: Communication within the team is important, next time we should have more team meetings to align the progress.
- Design a concise and elegant app instead of a "comprehensive" one.


---

## Comments about the project

Comment where you encountered the main difficulties while doing your project work. Discuss about the easiest/most difficult parts of the project. Provide convincing statements.

---

Difficulties:

- Understanding of RESTful API. It appeared abstract at first, which also misled my development. Fortunately, it was during my development that I felt the art of REST API.
- Figma UI design. I was not familiar with this tool, it took me many hours to learn. But the design part was fun. And now I can build a UI demo really fast using Figma. In last period, I had to refer to a UI sketch website!
- Build a mobile app code base from scratch. I was not familiar with flutter, too. We decided to use it because our team has diverse devices. We thought using flutter enables each one of us to participate. It turns out well, we now have Android release and Web release. But at the beginning it was really hard, evern after asking AI for help... And Figma's Figma-to-Flutter plugin helps, too.

Easiest part:

- API development: it was done after the understanding of the principles and REST packages provided a solid base. Once one interface was completed, it became extremely easy to finish.

---

## Comments about the course

Make sincere comments about the course. How this course could be improved? What should be changed? What should not be changed?

---

I find this course helpful. Hands-on experience on building a real web app system from nothing is highly valuable even for students who do not plan to become a web developer. The design philosophy behind REST API also reveals how standard facilitates developments.

There're several points I specifically like about this course:

- Rich materials to learn from. (although sometimes I lost myself because they are too long)
- Rractical technical details and hands-on exerciese, really helpful for the project development
- Professional code repository organization, code for different stages are clearly provided on github. More importantly, they successfully works.
- Periodical meeting helps to discover what is missing in time.

There are also some confusions. Here're some questions we were not sure about during development:

- How decoupled should the auxiliary service be? We ended up using a new container, but the code of this new service is still in the same repo as the API. It's confusing, because in the criteria, it says "it can be just an approximation of such behavior - the interaction part is what counts", but in project work assignment, it sometimes refers to the auxiliary service as the "third" repo, implying highly-decoupledness.

---

# Use of AI

**AI is forbidden in this section**