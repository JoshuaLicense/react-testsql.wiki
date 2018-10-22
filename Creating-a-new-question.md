# Creating a question
> Question building is separated and retrieved from a `.js` file using a dynamic `import()` returning an array of question objects. The questions are built in the `QuestionManager` (`\src\components\Question`) component inside the `ComponentDidMount()`. Questions are only rebuilt if no questions are cached on the: 
> - Client-side via. localStorage, or;
> - Server-side via. group membership.

## Question array object structure
> How a typical question object will look like.

#### Code
```javascript
{
  // Divide questions by question sets.
  // A set can be anything, and is divided at run time.
  // Each unique set found will be available to select in the question set drop down.
  set: String,
  // The question string template.
  // A string that contains named placeholders, populated when the question func is ran.
  question: String,
  // The answer string template.
  // The named placeholders SHOULD have the same names as the question placeholders above.
  answer: String,
  // The closure that will be ran to populate the placeholder values.
  // Returns an object where the key is the placeholder name whose value will take it's place.
  // The database object is passed to the callable.
  build: Function
}
```

#### Example
```javascript
{
  set: "Easy",
  build: db => {
    const tables = getTables(db, 1);

    const [{ table, column }] = getColumns(db, tables, 1, "INT");

    let [row1, row2] = getRows(db, table, column, 2);

    let question = `Display all the ${table} where the ${column} is between ${row1} and ${row2}. Use the SQL condition \`BETWEEN()\`.`;
    let answer = `SELECT * FROM ${table} WHERE ${column} BETWEEN ${row1} && ${row2}`;

    return {
      question,
      answer
    };
  }
}
```

> Returing a question string of: `Display name from orders`  
> The answer string would be: 
```sql 
SELECT `name` FROM `orders`;
```

## Question Helper functions
> The various functions you can use in the question object's `func()` to help build question placeholders.

### `getTables`
### `getColumns`
### `getRows`


