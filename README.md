# oddball-code-challenge-repo-1759942623793-krenik-front-end

# Coding Challenge

## Problem Description
Hello Brent, this coding challenge is designed for a Front End position and is set at an intermediate level. You will be tasked with building a simple web application using React that displays a list of users and allows for basic CRUD operations.

## Requirements
- Create a React application that fetches user data from a provided API endpoint.
- Display the list of users in a table format.
- Implement the ability to add a new user, edit an existing user, and delete a user from the list.
- Ensure that the application is responsive and has basic error handling for API requests.

## Technical Specifications  
- Use React for the front-end.
- The application should be built using functional components and hooks (useState, useEffect).
- You may use any CSS framework of your choice (e.g., Bootstrap, Tailwind).
- The application should communicate with an API endpoint, which will be provided in the starter files.

## Starter Files

### File 1: App.js
```javascript
import React, { useState, useEffect } from 'react';
import UserForm from './UserForm';
import UserTable from './UserTable';

const App = () => {
  const [users, setUsers] = useState([]);
  const [error, setError] = useState(null);

  useEffect(() => {
    fetch('https://api.example.com/users')
      .then(response => response.json())
      .then(data => setUsers(data))
      .catch(err => setError(err));
  }, []);

  const addUser = (user) => {
    setUsers([...users, user]);
  };

  const deleteUser = (id) => {
    setUsers(users.filter(user => user.id !== id));
  };

  return (
    <div>
      <h1>User Management</h1>
      {error && <div>Error: {error.message}</div>}
      <UserForm addUser={addUser} />
      <UserTable users={users} deleteUser={deleteUser} />
    </div>
  );
};

export default App;
```

### File 2: UserForm.js  
```javascript
import React, { useState } from 'react';

const UserForm = ({ addUser }) => {
  const [name, setName] = useState('');

  const handleSubmit = (e) => {
    e.preventDefault();
    const newUser = { id: Date.now(), name: name };
    addUser(newUser);
    setName('');
  };

  return (
    <form onSubmit={handleSubmit}>
      <input 
        type="text" 
        value={name} 
        onChange={(e) => setName(e.target.value)} 
        required 
      />
      <button type="submit">Add User</button>
    </form>
  );
};

export default UserForm;
```

### File 3: UserTable.js
```javascript
import React from 'react';

const UserTable = ({ users, deleteUser }) => {
  return (
    <table>
      <thead>
        <tr>
          <th>ID</th>
          <th>Name</th>
          <th>Actions</th>
        </tr>
      </thead>
      <tbody>
        {users.map(user => (
          <tr key={user.id}>
            <td>{user.id}</td>
            <td>{user.name}</td>
            <td>
              <button onClick={() => deleteUser(user.id)}>Delete</button>
            </td>
          </tr>
        ))}
      </tbody>
    </table>
  );
};

export default UserTable;
```

## Sample Data (if applicable)
No specific sample data is required as the application will fetch user data from the provided API endpoint.

## Evaluation Criteria
- Code quality and readability.
- Correctness of functionality (CRUD operations).
- Proper use of React hooks and components.
- Responsiveness of the application.
- Error handling implementation.

## Submission Instructions
Please submit your code in a zip file format including all relevant files (App.js, UserForm.js, UserTable.js). Ensure that your application is runnable and includes instructions for how to start it.