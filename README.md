import React, { useState } from "react";

const Formhandle = () => {
  const [name, setName] = useState("");
  const [email, setEmail] = useState("");

  function signup(e) {
    e.preventDefault();
    const user = {
      name: name,
      email: email,
    };
    console.log(user);
    alert("Hello");
  }

  return (
    <div>
      <form onSubmit={signup}>
        <div>
          <input
            type="text"
            placeholder="Name"
            value={name}
            onChange={(e) => setName(e.target.value)}
          />
        </div>

        <div>
          <input
            type="email"
            placeholder="Email"
            value={email}
            onChange={(e) => setEmail(e.target.value)}
          />
        </div>

        <div>
          <button type="submit">Submit</button>
        </div>
      </form>
    </div>
  );
};

export default Formhandle;








/////same function 


import React, { useState } from "react";

const Formhandle = () => {
  const [user, setUser] = useState({
    name: "",
    email: "",
  });

  function handleChange(e) {
    const { name, value } = e.target;
    setUser((prev) => ({
      ...prev,
      [name]: value,
    }));
  }

  function signup(e) {
    e.preventDefault();
    console.log(user);
    alert("Hello");
  }

  return (
    <div>
      <form onSubmit={signup}>
        <div>
          <input
            type="text"
            name="name"
            placeholder="Name"
            value={user.name}
            onChange={handleChange}
          />
        </div>

        <div>
          <input
            type="email"
            name="email"
            placeholder="Email"
            value={user.email}
            onChange={handleChange}
          />
        </div>

        <div>
          <button type="submit">Submit</button>
        </div>
      </form>
    </div>
  );
};

export default Formhandle;
