CREATE TABLE theater (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    name varchar(256) NOT NULL,
    location varchar(1024) NOT NULL
);


CREATE TABLE show_list (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    show_name VARCHAR(256) NOT NULL,
    director VARCHAR(256),
    reserve_start DATE NOT NULL,
    threater_id BIGINT NOT NULL,
    FOREIGN KEY (threater_id) REFERENCES theater(id)
);



CREATE TABLE show_schedule (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    show_id BIGINT NOT NULL,
    schedule_date DATE NOT NULL,
    schedule_time TIME NOT NULL,
    FOREIGN KEY (show_id) REFERENCES show_list(id)
);


CREATE TABLE seat_grade (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    show_id BIGINT NOT NULL,
    grade varchar(256) NOT NULL,
    price int NOT NULL,
    FOREIGN KEY (show_id) REFERENCES show_list(id)
);

CREATE TABLE theater_room (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    theater_id BIGINT NOT NULL,
    name varchar(256) NOT NULL,

    FOREIGN KEY (theater_id) REFERENCES theater(id)
);

CREATE TABLE theater_schedule (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    theater_room_id BIGINT NOT NULL,
    name varchar(256) NOT NULL,
    schedule_date DATE NOT NULL,
    schedule_time TIME NOT NULL,

    FOREIGN KEY (theater_room_id) REFERENCES theater_room(id)
);

CREATE TABLE seat (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    theater_room_id BIGINT NOT NULL,
    seat_grade_id BIGINT NOT NULL,
    seat_floor int NOT NULL,
    seat_row int NOT NULL,
    seat_number int NOT NULL,
    reserve_status char(1) NOT NULL default 'N',

    FOREIGN KEY (theater_room_id) REFERENCES theater_room(id),
    FOREIGN KEY (seat_grade_id) REFERENCES seat_grade(id)
);