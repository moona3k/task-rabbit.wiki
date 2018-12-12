```js
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "test_user1",
        fname: "Daniel",
        lname: "Moon",
        email: "moona3k@gmail.com"
      },
      2: {
        id: 2,
        username: "test_user2",
        fname: "Jesse",
        lname: "Wong",
        email: "jesse@appacademy.io"
      },
      3: {
        id: 3,
        username: "test_user3",
        fname: "Jennifer",
        lname: "Kennedy",
        email: "jenken@appacademy.io"
      }
    },
    taskers: {
      1: {
        id: 1,
        hourly_rate: 25.50,
        bio_long: "As part of the TaskRabbit community, I pride myself on helping people with various types of work in a way that not only saves money but also time. Money can be replaced but time is unfortunately something we all good use more of.",
        bio_short: "Keep the TaskPoster updated on the task and to make sure the task is completed. No Excuses!",
        status: "Elite Tasker",
        user_id: 2
      },
      2: {
        id: 2,
        hourly_rate: 59.99,
        bio_long: "I am a very responsible and hard working person who always try to find the best way to solve your problem and fix whatever you need.",
        bio_short: "To finish your task as fast and efficient as possible and help you to solve your problem whether it is moving, cleaning or fixing things in order for you to meet your needs.",
        user_id: 3
      },
    },
  tasks: {
    1: {
      id: 1,
      category: "Mounting",
      interest: "Ready to book",
      location: "825 Battery St, San Francisco, CA, USA",
      size: "medium",
      vehicle: "none",
      detail: "I need to move from point A to point B this weekend"
    },
  },
  reviews: {
    1: {
      id: 1,
      title: "Best tasker ever",
      body: "He did an superb job at building my ikea furniture",
      rating: 5,
      author_id: 2,
      tasker_id: 1
    }
  }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"]
  },
  session: { currentUserId: 3 }
}
```