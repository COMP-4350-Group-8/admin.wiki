# System Design

## Architecture


## Database Structure


## API Endpoints


## Network

## Sequence Diagrams

### [Core Feature 1] Ability to Share the Current Path Taken

```mermaid
sequenceDiagram

participant R as Racer(s)
participant C as Race Coordinator 
participant B as Backend

loop Every (Time interval)
    alt has Internet Connection
        R ->>+ B: send Location
        B -->>+ C: send Location of Racer

        C ->>- B: send Location of Racers(s)
        B -->>- R: send Location of Racer(s)
    else has RC Connection
        R ->>+ C: send Location
        C -->>+ B: send Location of Racer(s)
        B -->>- C: send Location of Racer(s)
        C -->>- R: send locaiton of Racers(s)
        Note over B: Hold Transfers
    else has No Connection
        Note over R,B: Hold Transfers
    end
    opt Update Both
        R ->>+ B: send Location
        B -->>- C: send Location of Racer

        R ->>+ C: send Location
        C -->>- B: send Location of Racer
    end
end
```

### [Core Feature 2] Server can Handle Moderate Loads

### [Core Feature 3] Ability to Manage Race Course

### [Core Feature 4] Offline Capabilities

```mermaid
sequenceDiagram

participant R as Racer(s)
participant C as Race Coordinator 
participant B as Backend

loop Every (Time interval)
    alt has RC Connection
        R ->>+ C: send Info
        C -->>- R: send Info of Racers(s)
        Note over B: Hold Transfers
    else has No Connection
        Note over R,B: Hold Transfers
    end
end

```

### [Core Feature 5] Ability to See Race Results

```mermaid
sequenceDiagram

participant R as Racer(s)
participant C as Race Coordinator 
participant B as Backend

alt has Internet Connection
    R ->>+ B: request Race Results
    B ->>+ C: check for race updates
    C -->>- B: send any race updates
    B -->>- R: send Race Results

else has RC Connection
    R ->>+ C: request Race Results
    C -->>- R: send Race Results

else has No Connection
    Note over R,B: Hold Request
end

```