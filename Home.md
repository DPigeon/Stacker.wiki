**Flow Diagram**

```mermaid
graph TD;
    Game-->SoundAPI;
    SoundAPI-->Game;
    Game-->Firebase;
    Firebase-->Game;
    Game-->WebApp;
    WebApp-->Game
    Firebase-->WebApp;
    User-->WebApp;
```
**Sequence Diagram**
```mermaid
sequenceDiagram
    participant User
    participant WebApp
    participant Game
    participant SoundAPI
    participant Firebase
    User->>WebApp: Button
    WebApp->>Game: WebSocket
    Game->>SoundAPI: WebSocket
    SoundAPI->>Game: WebSocket
    Game->>WebApp: WebSocket
    Firebase->>Game: getScore()
    Game->>Firebase: addUser()
    WebApp->>Firebase: getScore()
    
```