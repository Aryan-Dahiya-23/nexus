# Verify real-time chat

Follow the [quick start](../README.md#quick-start) and use two browser profiles so each account has its own session. The public demo uses seeded content. Use signed-in accounts for this check.

## Check the API first

```sh
curl -i http://localhost:4000/health/live
curl -i http://localhost:4000/health/ready
```

Expect 200 from both. A 503 from readiness means the process is running but MongoDB is disconnected. If neither responds, check the server startup log, `MONGO_URL`, `SECRET_KEY` and port.

## Trace a message

1. Open `http://localhost:5174` in both profiles. Register or sign in as two different users. Inspect `GET /auth/verify` in each browser to confirm the identities.
2. Start a direct conversation and open it in both windows. In the Socket.IO traffic, look for `join conversation` with the same conversation ID. The server derives the user from the session and checks membership before joining the room.
3. Send a distinctive line from the first account. Check that it appears in the second window without a refresh. Reply from the second account.
4. Reload both windows. Inspect `GET /conversation/:conversationId/messages` for the saved messages. Open another chat and return to test leaving and rejoining.

## Isolate failures

- **Sign-in succeeds but the socket disconnects.** Check that the handshake carries the session cookie. Use the same hostname throughout and compare the browser origin with `CLIENT_URL` and the API base with `VITE_URL`.
- **A message appears only after reload.** Check room joins and live events in [chatSockets.js](../server/sockets/chatSockets.js). Multiple tabs in the same profile share an account.
- **A message disappears after reload.** Inspect the write response and history request against the [conversation routes](../server/routes/conversation.js). Check that the signed-in user belongs to that conversation.

Run `npm run test:server` for backend regressions or `npm test` from the root to include the client build.
