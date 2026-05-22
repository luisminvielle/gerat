```
                         ╔════╗
 ██████╗ ███████╗██████╗  █████╗ ████████╗
██╔════╝ ██╔════╝██╔══██╗██╔══██╗╚══██╔══╝
██║  ███╗█████╗  ██████╔╝███████║   ██║
██║   ██║██╔══╝  ██╔══██╗██╔══██║   ██║
╚██████╔╝███████╗██║  ██║██║  ██║   ██║
 ╚═════╝ ╚══════╝╚═╝  ╚═╝╚═╝  ╚═╝   ╚═╝
       c o n n e c t e d   s a f e b o x e s
```

# GERÄT

**Connected safeboxes. Hardware and software, built and run between 2016 and 2025.**

> In *Gravity's Rainbow*, the Schwarzgerät is the black device sealed inside rocket 00000:
> the part everyone hunts and no one quite sees. This project took the name on purpose.
> A *Gerät* is just an apparatus, a thing that does its job in the dark. Ours opens a
> safebox when the right person asks.

GERÄT is a safebox system. A small device sits inside each safebox, watches the door, and
reports to a central server. An operator opens any safebox from a browser, reads its state
in real time, and keeps the full record of who opened what and when. Luis Minvielle built it
with a team of engineers, and retail companies ran it in their own stores.

This public repository holds the demo front end (`index.html`). The firmware, the PCB
design, and the production backend stay in a private repository.

## Objectives

- Put a low-cost device inside a safebox that reports its state and obeys remote commands.
- Let an operator open any safebox from anywhere, behind real authentication.
- Keep an honest record of every open, close, and alarm.
- Show safebox state to operators as it happens, not on a page refresh.

## How it fits together

```mermaid
flowchart LR
    subgraph Store["Inside the store"]
        BOX["Safebox"]
        MCU["Präffen device<br/>ATmega328 + Ethernet<br/>relay · buzzer · door sensor · button"]
        BOX --- MCU
    end
    MCU -- "status check, fixed cycle" --> API["Node / Express API<br/>on Heroku"]
    API <--> DB[("MongoDB Atlas")]
    API -- "Socket.io, real time" --> UI["Operator dashboard<br/>in the browser"]
    OP(("Operator")) --> UI
```

The device runs on an ATmega328 with an Ethernet link. It carries a relay for the lock, a
buzzer, a door sensor, and a button. It checks in with the server on a fixed cycle and acts
on whatever command is waiting. The server runs on Node and Express, stores state in MongoDB,
and pushes live updates to the dashboard over Socket.io.

## Opening a safebox

```mermaid
sequenceDiagram
    actor Operator
    participant Dashboard
    participant Server as Server (Express)
    participant Safebox
    Operator->>Dashboard: Ask to open a safebox
    Dashboard->>Server: Authenticated command (JWT)
    Server->>Server: Queue the command, write to history
    Safebox->>Server: Periodic status check
    Server-->>Safebox: Hand over the pending command
    Safebox->>Safebox: Drive the relay, release the lock
    Safebox->>Server: Report the new state
    Server-->>Dashboard: Live update (Socket.io)
    Dashboard-->>Operator: Safebox shows as open, logged in history
```

Commands travel one way, through the server, so the device never takes orders straight from
the open internet. Every operator action is authenticated and written to history before the
safebox reports back as open.

## Tech stack

| Layer | What it uses |
|---|---|
| **Hardware** | ATmega328, Ethernet, relay, buzzer, door sensor, button. Firmware in Arduino C. |
| **Backend** | Node.js, Express 4, Mongoose 5, Socket.io 2, Passport.js (JWT), EJS |
| **Front end** | Bootstrap 4 (Solarized), jQuery, Chart.js, Moment.js |
| **Infrastructure** | Heroku for hosting, MongoDB Atlas for data, Docker for local development |

## Results

- A full hardware and software system that ran from 2016 to 2025.
- Real deployments with retail companies, tested in working stores.
- A live operator dashboard with per-safebox history and charts.
- A device cheap enough to put in every safebox, steady enough to trust with the lock.

## A note on the name

The umlaut is not decoration. *Gerät* is German for device or apparatus. Pynchon readers will
catch the wink: a quiet fleet of safeboxes, each one reporting home on its own schedule, makes
its own small postal conspiracy. Somewhere along the line, a muted post horn is probably listening.

## Status

The live demo shows the operator view with sample data. The full system is archived in private.
This page stays public as a record of the project.

## References

- Thomas Pynchon, *Gravity's Rainbow* (1973). The Schwarzgerät, the device at the center of the rocket.
- Thomas Pynchon, *The Crying of Lot 49* (1966). W.A.S.T.E., the muted post horn, and a postal system that runs underground.
