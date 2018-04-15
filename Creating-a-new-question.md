# Creating a question
> Question building is separated and retrieved from a `.js` file using a dynamic `import()` returning an array of question objects. The questions are built on `ComponentDidMount()` **if they are not already built** (stored in `localStorage`).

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
    func: Function
}
```

#### Example
```javascript
{
    set: "Easy",
    question: "Display {column} from {table}",
    answer: "SELECT `{column}` from `{table}`;",
    func: db => {
        // Fetching logic...
        return {
            column: "name",
            table: "orders",
        }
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


