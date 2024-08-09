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
    WebApp->>Game: ws[connect]
    Game->>SoundAPI: ws[connect]
    Game->>Firebase: connect
    User->>WebApp: Button(stack)
    WebApp->>Game: ws[stack]
    Game->>SoundAPI: ws[sendAndEmit]
    Game->>WebApp: ws[updateUI]
    Game->>Firebase: addUser
    Firebase->>Game: getScore
    User->>WebApp: Navigate(HighScores)
    WebApp->>Firebase: getScore
    
```