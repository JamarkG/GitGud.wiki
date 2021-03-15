# Welcome to the GitGud project Wiki!

### Description

***
* The app is a question-and-answer website for all things gaming. Users can post questions for other users to respond to, share tips and tricks, and discuss topics related to gaming. Users can register and login or use the demo account. When logged in, users can search for anything in the search bar, search for posts associated with pre-defined topics, as well as create a post or comment. Users can also edit their profile information.

### How to start a development environment
* Clone project
* npm install
* Generate & add .env SessionSecret
* npm start
* Visit localhost:8080/

***

### Technologies Used
* JavaScript
* Node.js
* Node Version Manager
* Sequelize
* HTML
* Pug
* CSS

***

### Link to site
* https://gitgud-app.herokuapp.com/

***

### Link to Wiki docs

***

### Discussion of two features that show off the team's technical abilities
* Feature #1: 
** API:
* Feature #2:
** Sequelize Database Querying. We used logical combinations, filters, and operator aliases to deliver a seamless database interaction.

***

### Discussion of both challenges faced and the way the team solved them
* Challenge #1:
** Complex CSS. We should have planned further in advance how to organize all of our CSS into different files, as right now we have one with ~700 lines.
* Challenge #2: 
** API. Working with APIs is difficult, and we had a learning curve.
* Challenge #3:
** Complex database querying. We ran into syntax challenges and confusion around join tables.

***

### Code snippets to highlight the best code
`router.get('/search/?', asyncHandler(async (req, res) => {
    if (req.query.topic) {

        const topicId = req.query.topic // 2
        let array = [];
            //get all post id's where the topic id is equal to the topicId on postTopics if the query is a topic
        const postTopics = await db.PostTopic.findAll({ where: { topicId }})
        if (postTopics[0]) {
            postTopics.forEach(postTopic => {
                array.push(postTopic.dataValues.postId)
            })
            const posts = await db.Post.findAll({
                where: {
                    id: {
                        [Op.in]: array
                    }
                }
            })
            res.render('search', { posts })
        } else {
            const noReturnMessage = 'Your search did not return any results!';
            res.render('search', { noReturnMessage })
        }
    }
    else if (req.query.search) {
        const searchInsensitive = req.query.search.toLowerCase()
        const topic = await db.Topic.findOne({
					where: {
						name: {
							[Op.or]: {
								[Op.iLike]: `%${req.query.search}%`,
								[Op.substring]: req.query.search,
								[Op.substring]: searchInsensitive,
							},
						},
					},
				});
        if (!topic){
            const searchPosts = await db.Post.findAll({
                where: {
                    [Op.or]: {
                        title: {
                            [Op.or]:[
                                {[Op.substring]: req.query.search},
                                {[Op.substring]: searchInsensitive},
                                {[Op.startsWith]: req.query.search},
                                {[Op.startsWith]: searchInsensitive}
                            ]
                        },
                        textField: {
                            [Op.or]:[
                                {[Op.substring]: req.query.search},
                                {[Op.substring]: searchInsensitive},
                                {[Op.startsWith]: req.query.search},
                                {[Op.startsWith]: searchInsensitive}
                            ]
                        }
                    }
                }
            })
            console.log(searchPosts);
            if (searchPosts[0]){
                return res.render('search', { searchPosts });
            }
            else {
                const noReturnMessage = "Your search did not return any results!";
                return res.render("search", { noReturnMessage });
            }
        }
        const topicID = topic.dataValues.id
        let array = [];
            //get all post id's where the topic id is equal to the topicId on postTopics if the query is a topic
        const postTopics = await db.PostTopic.findAll({ where: { topicId: topicID}})
        if (postTopics[0]) {
             postTopics.forEach(postTopic => {
                array.push(postTopic.dataValues.postId)
            })
            const posts = await db.Post.findAll({
                where: {
                    id: {
                        [Op.in]: array
                    }
                }
            })
            res.render('search', { posts })
        } else {
            const noReturnMessage = 'Your search did not return any results!';
            res.render('search', { noReturnMessage })
        }
    } else {
      const noReturnMessage = "Your search did not return any results!";
      res.render("search", { noReturnMessage });
    }
  })
);`

