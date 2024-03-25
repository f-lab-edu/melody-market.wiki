```
CREATE TABLE melody_user (
  id bigint AUTO_INCREMENT PRIMARY KEY,
  login_id varchar(50) NOT NULL,
  username varchar(50) NOT NULL,
  user_password varchar(256) DEFAULT NULL,
  nickname varchar(50) NOT NULL,
  email varchar(256) NOT NULL,
  birth_date date NOT NULL,
  join_date date NOT NULL,
  membership_level int NOT NULL
)
```
```
CREATE TABLE theater (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    user_id BIGINT NOT NULL,
    name varchar(256) NOT NULL,
    location varchar(1024) NOT NULL,
    FOREIGN KEY (user_id) REFERENCES melody_user(id)
);
```
```
CREATE TABLE shows (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    show_name VARCHAR(256) NOT NULL,
    director VARCHAR(256),
    reserve_start_date DATE NOT NULL,
    user_id BIGINT NOT NULL,
    threater_id BIGINT NOT NULL,
    FOREIGN KEY (user_id) REFERENCES melody_user(id),
    FOREIGN KEY (threater_id) REFERENCES theater(id)
);
```
```
CREATE TABLE show_schedule (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    show_id BIGINT NOT NULL,
    theater_reserve_id bigint NOT NULL,
    show_date DATE NOT NULL,
    FOREIGN KEY (show_id) REFERENCES shows(id),
    FOREIGN KEY (theater_reserve_id) REFERENCES theater_reserve(id)
);
```
```
CREATE TABLE theater_reserve (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    theater_room_id BIGINT NOT NULL,
    grade varchar(256) NOT NULL,
    price int NOT NULL,
    FOREIGN KEY (theater_room_id) REFERENCES theater_room(id)
);
```
```
CREATE TABLE theater_room (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    theater_id BIGINT NOT NULL,
    name varchar(256) NOT NULL,

    FOREIGN KEY (theater_id) REFERENCES theater(id)
);
```
```
CREATE TABLE seat (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    theater_room_id BIGINT NOT NULL,
    seat_floor int NOT NULL,
    seat_row int NOT NULL,
    seat_number int NOT NULL,

    FOREIGN KEY (theater_room_id) REFERENCES theater_room(id)
);
```
```
CREATE TABLE show_seat (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    show_schedule_id BIGINT NOT NULL,
    seat_id BIGINT NOT NULL,

    FOREIGN KEY (show_schedule_id) REFERENCES show_schedule(id),
    FOREIGN KEY (seat_id) REFERENCES seat(id)
);
```
