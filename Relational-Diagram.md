```
CREATE TABLE Registered_User (
    username VARCHAR(50),
    password VARCHAR(50) NOT NULL,
    user_email VARCHAR(50) NOT NULL,
    user_password VARCHAR(50) NOT NULL,
    user_phone VARCHAR(50) NOT NULL,
    user_address VARCHAR(50) NOT NULL,
    user_type VARCHAR(50) NOT NULL,
    PRIMARY KEY(username)
);

CREATE TABLE Blocked_List(
    username VARCHAR(50),
    blocked_user VARCHAR(50) NOT NULL,
    ForeignKey(username) REFERENCES Registered_User(username),
    ForeignKey(blocked_user) REFERENCES Registered_User(username),
    PRIMARY KEY(username, blocked_user)
);

CREATE TABLE Muted_List(
    username VARCHAR(50),
    muted_user VARCHAR(50) NOT NULL,
    ForeignKey(username) REFERENCES Registered_User(username),
    ForeignKey(muted_user) REFERENCES Registered_User(username),
    PRIMARY KEY(username, muted_user)
);

CREATE TABLE Following_List(
    username VARCHAR(50),
    following_user VARCHAR(50) NOT NULL,
    ForeignKey(username) REFERENCES Registered_User(username),
    ForeignKey(following_user) REFERENCES Registered_User(username),
    PRIMARY KEY(username, following_user)
);

CREATE TABLE Follower_List(
    username VARCHAR(50),
    follower_user VARCHAR(50) NOT NULL,
    ForeignKey(username) REFERENCES Registered_User(username),
    ForeignKey(follower_user) REFERENCES Registered_User(username),
    PRIMARY KEY(username, follower_user)
);

CREATE TABLE Post(
    post_id INT AUTO_INCREMENT,
    author VARCHAR(50),
    text VARCHAR(50) NOT NULL,
    publication_date DATE NOT NULL,
    edit_date DATE NOT NULL,
    title VARCHAR(50) NOT NULL,
    picture VARCHAR(50) NOT NULL,
    comment_count INT NOT NULL,
    like_count INT NOT NULL,
    bookmark_count INT NOT NULL,
    PRIMARY KEY(post_id),
    ForeignKey(author) REFERENCES Registered_User(username)
);

CREATE TABLE Profile(
    username VARCHAR(50),
    email VARCHAR(50) NOT NULL,
    biography VARCHAR(50) NOT NULL,
    profile_picture VARCHAR(50) NOT NULL,
    registration_date DATE NOT NULL,
    PRIMARY KEY(username),
    ForeignKey(username) REFERENCES Registered_User(username)
);
```