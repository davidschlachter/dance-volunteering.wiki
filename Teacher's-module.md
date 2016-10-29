## Summary

Using a Google spreadsheet for scheduling teachers has a couple strong points:

- Easy to edit (no need to log in, just type)
- Edits are attributable and versioned

Some opportunities that a new system could offer would be:

- Integration with the volunteering tool (automatically list the teachers each week)
- Email reminders for teachers
- Less maintenance (no need to manually create schedules)

## Implementation ideas

I picture a card-based interface with a card for each week, with the coming week on top, and following weeks underneath.

![Design](https://i.imgur.com/qV93ZCx.jpg)

For assigning teachers to a week, I picture an interface similar to tagging people on Facebook. The list of people would be from the list of teachers. If a person isn't on the list but is a user on the site, an alert would be triggered checking that this really is the person intended. If a person is not a user on the site, a new tag not associated to a user would be created (like on Facebook too).

Once someone has been added as a teacher, they can then volunteer to teach. When someone is volunteered as a teacher for a week, they should get an email telling them and also letting them know who else would be teaching, and who volunteered them.

For the URL, I like `teach.swingottawa.ca`. Having a separate URL keeps `volunteer.swingottawa.ca` free from clutter. If the Virtual Hosts could be implemented in the node app, this would save a lot of back-porting as changes are made to either function.

## Database structures

````javascript
// Define the teachingWeek model
var teachingWeek = new mongoose.Schema({
  date: Date,                // The date
  version: {                 // The version of the change to this week
    type: Number,
    min: 0
  },
  intermediateTeachers: [{   // An array of teachers 
    type: Schema.Types.ObjectId,
    ref: 'User'
  }],
  intermediateTopic: String, // The topic of the intermediate lesson
  beginnerTeachers: [{       // An array of teachers 
    type: Schema.Types.ObjectId,
    ref: 'User'
  }]
});
````

The `userModel` also needs an `isTeacher` attribute. This could be either updated the moment that the user is volunteered, or weekly with the `isNewUser` fields.