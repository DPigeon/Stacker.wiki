**Stacker Sequence Diagram**
```mermaid
sequenceDiagram
    participant User
    participant GameWebApp
    participant Game
    participant SoundWebApp
    participant SoundAPI
    participant Firebase
    GameWebApp->>Game: ws[connect]
    Game->>SoundAPI: ws[connect]
    Game->>Firebase: connect
    User->>GameWebApp: Button(stack)
    GameWebApp->>Game: ws[stack]
    Game->>SoundAPI: ws[sendAndEmit]
    Game->>GameWebApp: ws[updateUI]
    Game->>Firebase: addUser
    Firebase->>Game: getScore
    User->>GameWebApp: Navigate(HighScores)
    GameWebApp->>Firebase: getScore
    User->>SoundWebApp: Slider(volume)
    SoundWebApp->>SoundAPI: updateVolume
```