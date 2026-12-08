# The Builder Pattern

Types which are made up step by step use the builder pattern. A mutable builder collects the type's parts, and its
`build()` method makes the type, which is immutable from then on. The pattern was first used to get the best trade-off
between the costs and the benefits of the standard library on small devices: a builder holds collections which items
are added to, and `build()` will usually call `.shrink_to_fit()` on them.

The conventions for builders are that they:

- are constructed by calling the `builder()` associated function on the type being constructed, e.g.
  `TaskManager::builder()`;
- provide chainable methods with names starting `with_`, which take the builder by value, `self`, and return it, e.g.

  ```rust
  TaskManager::builder()
      .with_task(task1)?
      .with_task(task2)?
      .build();
  ```

- provide methods which change a builder in place, through `&mut self`, with names starting `add_` for adding an item
  to a collection, and `set_` for setting a single value, e.g.

  ```rust
  let mut builder = TaskManager::builder()
      .with_task(task1)?;

  builder.add_task(task2)?;
  builder.set_name("tasks");

  builder.build();
  ```

- have a `build(self)` method, which consumes the builder;
- have methods which either return their result directly, if they cannot fail, or return a `Result` of it.
