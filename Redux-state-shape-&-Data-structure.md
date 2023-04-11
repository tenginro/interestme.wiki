```js
backend return data structure for error {message: "", errors: }

pinData = { id, name, url, description, category(name), user_id, boards, user_saved };
userData = {email, id, username};
boardData= {id, user_id, name, description, board_cover, secret}

store = {
  session: {
    user: userData,
  },
  pins: {
    allPins: {
      [pinId]: pinData,
    },
    singlePin: {
      pinData,
      User: {
        userData,
      },
      (to discuss) MoreLikeThis:{ Pins: { [pinId]: url }
    },
  },
  boards: {
    allBoards: {
      [boardId]: boardData,
    },
    singleBoard: {
      boardData,
      Pins: {
        pinData,
      },
      User: {
        userData,
      },
    },
  },
};
```