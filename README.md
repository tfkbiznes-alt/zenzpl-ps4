/* =========================================================
   ZENZPL - PS4 DUALSHOCK 4 - GAMEPAD VIEWER
   CZARNY + BŁĘKITNY
   ========================================================= */

body {
    background: transparent !important;
}

.controller.ds4 {
    --zenz-blue: #35d9ff;

    background: #050607 !important;
    background-image: none !important;
    border-color: #11161a !important;

    box-shadow:
        0 0 18px rgba(53, 217, 255, 0.12),
        inset 0 0 30px rgba(0, 0, 0, 0.85) !important;
}

/* =========================================================
   OBUDOWA - CZARNA
   ========================================================= */

.controller.ds4 .front {
    background: #050607 !important;
    background-image: none !important;
}

/* =========================================================
   D-PAD - BŁĘKITNY
   ========================================================= */

.controller.ds4 .dpad {
    filter: none !important;
}

.controller.ds4 .dpad .face,
.controller.ds4 .dpad > div {
    background: #080c0f !important;

    border-color: var(--zenz-blue) !important;

    color: var(--zenz-blue) !important;

    box-shadow:
        0 0 7px rgba(53, 217, 255, 0.28),
        inset 0 0 8px rgba(0, 0, 0, 0.8) !important;
}

/* D-PAD WCIŚNIĘTY */

.controller.ds4 .dpad .pressed,
.controller.ds4 .dpad > div.pressed {
    background: var(--zenz-blue) !important;

    border-color: #ffffff !important;

    color: #000000 !important;

    box-shadow:
        0 0 10px var(--zenz-blue),
        0 0 22px rgba(53, 217, 255, 0.75) !important;
}

/* =========================================================
   ANALOGI - BŁĘKITNE
   ========================================================= */

.controller.ds4 .stick {
    background: var(--zenz-blue) !important;

    border: 3px solid #061014 !important;

    border-radius: 50% !important;

    box-shadow:
        0 0 9px rgba(53, 217, 255, 0.45),
        inset 0 0 10px rgba(0, 0, 0, 0.65) !important;
}

/* ANALOG WCIŚNIĘTY */

.controller.ds4 .stick.pressed {
    background: #ffffff !important;

    border-color: var(--zenz-blue) !important;

    box-shadow:
        0 0 12px var(--zenz-blue),
        0 0 25px var(--zenz-blue) !important;
}

/* =========================================================
   SHARE
   ========================================================= */

.controller.ds4 .back {
    color: var(--zenz-blue) !important;

    text-shadow:
        0 0 5px var(--zenz-blue),
        0 0 12px rgba(53, 217, 255, 0.55) !important;

    filter: none !important;
}

.controller.ds4 .back.pressed {
    color: #ffffff !important;

    text-shadow:
        0 0 6px #ffffff,
        0 0 15px var(--zenz-blue),
        0 0 25px var(--zenz-blue) !important;
}

/* =========================================================
   OPTIONS
   ========================================================= */

.controller.ds4 .start {
    color: var(--zenz-blue) !important;

    text-shadow:
        0 0 5px var(--zenz-blue),
        0 0 12px rgba(53, 217, 255, 0.55) !important;

    filter: none !important;
}

.controller.ds4 .start.pressed {
    color: #ffffff !important;

    text-shadow:
        0 0 6px #ffffff,
        0 0 15px var(--zenz-blue),
        0 0 25px var(--zenz-blue) !important;
}

/* =========================================================
   TOUCHPAD
   ========================================================= */

.controller.ds4 .touchpad {
    background: #07090b !important;

    background-image: none !important;

    border-color: #171d21 !important;

    box-shadow:
        inset 0 0 18px rgba(0, 0, 0, 0.9),
        0 0 8px rgba(53, 217, 255, 0.08) !important;
}

/* NAPIS ZENZPL */

.controller.ds4 .touchpad::after {
    content: "ZENZPL" !important;

    position: absolute !important;

    left: 50% !important;
    top: 50% !important;

    transform: translate(-50%, -50%) !important;

    color: var(--zenz-blue) !important;

    font-family: Arial, Helvetica, sans-serif !important;

    font-size: 22px !important;

    font-weight: 900 !important;

    letter-spacing: 4px !important;

    white-space: nowrap !important;

    text-shadow:
        0 0 5px var(--zenz-blue),
        0 0 12px rgba(53, 217, 255, 0.65) !important;

    pointer-events: none !important;
}

/* TOUCHPAD WCIŚNIĘTY */

.controller.ds4 .touchpad.pressed {
    border-color: var(--zenz-blue) !important;

    box-shadow:
        inset 0 0 18px rgba(53, 217, 255, 0.12),
        0 0 18px rgba(53, 217, 255, 0.55) !important;
}

/* =========================================================
   L1 / R1
   ========================================================= */

.controller.ds4 .bumper {
    background: #080b0d !important;

    border-color: #151b1f !important;
}

.controller.ds4 .bumper.pressed {
    background: var(--zenz-blue) !important;

    border-color: #ffffff !important;

    box-shadow:
        0 0 15px var(--zenz-blue) !important;
}

/* =========================================================
   L2 / R2
   ========================================================= */

.controller.ds4 .trigger {
    background: #080b0d !important;

    border-color: #151b1f !important;
}

.controller.ds4 .trigger.pressed {
    background: var(--zenz-blue) !important;

    border-color: #ffffff !important;

    box-shadow:
        0 0 15px var(--zenz-blue) !important;
}

/* =========================================================
   PRZYCISKI △ ○ × □
   ========================================================= */

.controller.ds4 .button {
    filter: none !important;
}

.controller.ds4 .button.pressed {
    filter:
        brightness(1.7)
        drop-shadow(0 0 7px var(--zenz-blue))
        drop-shadow(0 0 15px rgba(53, 217, 255, 0.65)) !important;
}

/* =========================================================
   PS BUTTON
   ========================================================= */

.controller.ds4 .meta.pressed {
    filter:
        brightness(2)
        drop-shadow(0 0 7px #ffffff)
        drop-shadow(0 0 16px var(--zenz-blue)) !important;
}
