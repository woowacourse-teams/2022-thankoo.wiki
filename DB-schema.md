``` sql
DROP TABLE IF EXISTS coupon;
DROP TABLE IF EXISTS member;
DROP TABLE IF EXISTS reservation;

CREATE TABLE member
(
    id          BIGINT(0) NOT NULL AUTO_INCREMENT,
    name        VARCHAR(50) NOT NULL,
    email       VARCHAR(255) NOT NULL,
    social_id   VARCHAR(255) NOT NULL,
    image_url   VARCHAR(255) NOT NULL,
    created_at  DATETIME    NOT NULL,
    modified_at DATETIME    NOT NULL,
    PRIMARY KEY (id)
) DEFAULT CHARSET=utf8mb4
ENGINE=InnoDB;

CREATE TABLE coupon
(
    id          BIGINT(0) NOT NULL AUTO_INCREMENT,
    sender_id   BIGINT(0) NOT NULL,
    receiver_id BIGINT(0) NOT NULL,
    coupon_type VARCHAR(20)  NOT NULL,
    title       VARCHAR(50)  NOT NULL,
    message     VARCHAR(255) NOT NULL,
    status      VARCHAR(20)  NOT NULL,
    created_at  DATETIME     NOT NULL,
    modified_at DATETIME     NOT NULL,
    PRIMARY KEY (id),
    FOREIGN KEY (sender_id) REFERENCES member (id),
    FOREIGN KEY (receiver_id) REFERENCES member (id)
) DEFAULT CHARSET=utf8mb4
ENGINE=InnoDB;

CREATE TABLE reservation 
(
    id            BIGINT(0) NOT NULL AUTO_INCREMENT,
    meeting_date  DATETIME NOT NULL,
    meeting_time  DATETIME NOT NULL,
    time_zone     VARCHAR(20) NOT NULL,
    status        VARCHAR(20) NOT NULL,
    coupon_id     BIGINT(0) NOT NULL,
    created_at    DATETIME  NOT NULL,
    modified_at   DATETIME  NOT NULL
    PRIMARY KEY (id),
    FOREIGN KEY (coupon_id) REFERENCES member(id)
) DEFAULT CHARSET=utf8mb4
ENGINE=InnoDB;
```
![image](https://user-images.githubusercontent.com/37966705/180703208-14fe1d78-f9d1-4969-8af1-058dedbc7967.png)
