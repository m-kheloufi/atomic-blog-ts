📘 Atomic Blog – Context API Example

This project is a small blog application that demonstrates the difference between passing props manually and using React Context API to manage and share state between components.

🔴 Before Context API (the traditional way)

In the first version, we used useState inside App to store:

All posts (posts).

The search query (searchQuery).

Dark mode state (isFakeDark).

Then we passed these values (and functions like onAddPost, onClearPosts) as props down to many components:
Header → SearchPosts,
Header → Results,
Main → FormAddPost,
Archive → onAddPost, etc.

⚠️ This caused what’s called prop drilling: passing props through multiple layers until they reach the components that actually need them.

🟢 After Context API

We created PostContext using createContext.

We wrapped the app with PostProvider, which is responsible for storing and managing:

Posts (posts, including search filtering).

Functions such as onAddPost and onClearPosts.

The search query (searchQuery) and its setter.

We created a custom hook usePostContext to easily access the context instead of calling useContext everywhere.

Now, instead of passing props manually, any component can simply call:

const { posts, onAddPost, searchQuery, setSearchQuery } = usePostContext();

directly without receiving props.

✅ Result: cleaner code, easier to maintain, and more scalable.

📝 Key Learnings

Prop drilling makes code harder to maintain and scale.

Context API allows us to share state across distant components without passing props.

Splitting the logic into a Provider and a custom hook (usePostContext) makes the code cleaner.

The Provider needs children:

const PostProvider: React.FC<{ children: ReactNode }>

Derived state (like searchedPosts) can be computed inside the Provider and shared across components.

With ESLint and Fast Refresh, it’s better to separate files:

PostContext.tsx → Provider

usePostContext.ts → Hook

🚀 Conclusion

The old approach worked, but became complex as the project grew.

The new approach with Context API provides a single source of truth and keeps state management organized.

This is a great first step before moving to larger state management libraries like Redux or Zustand.
