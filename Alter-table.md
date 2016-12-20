
  CREATE TABLE Item1(
      itemId          INTEGER PRIMARY KEY AUTOINCREMENT,
      sellerId        INT                   NOT NULL,
      name            VARCHAR(100)          NOT NULL,
      description     TEXT,
      imgPath         VARCHAR(100),
      postDate        DATETIME,
      avialableDate   DATETIME,
      expireDate      DATETIME,
      price           REAL CHECK(price > 0) NOT NULL,
      category1       VARCHAR(20)           NOT NULL,
      category2       VARCHAR(20)           NOT NULL,
      isDeliver       BOOLEAN               NOT NULL,
      condition       VARCHAR(10)           NOT NULL,
      pickUpAddress   VARCHAR(100),
      numOflikes      INT CHECK(numOflikes >= 0),
      contactOptions  varchar(100) not null default '',
      FOREIGN KEY (category1) REFERENCES Category(categoryId),
      FOREIGN KEY (category2) REFERENCES Category(categoryId),
      FOREIGN KEY (sellerId) REFERENCES UserDetail(userId)
  );
  insert into Item1 select * from Item;
  drop table Item;
  alter table Item1 rename to Item;