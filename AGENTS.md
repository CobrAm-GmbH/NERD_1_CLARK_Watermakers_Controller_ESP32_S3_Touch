# N.E.R.D. 1 Clark Touch – Development Rules

## General rules

- This is production firmware for marine watermakers.
- Preserve existing validated functionality.
- Make only changes explicitly requested by the user.
- Do not refactor unrelated code.
- Do not rename existing internal variables unnecessarily.
- Do not introduce new dependencies without approval.

## Development environment

- Preserve the existing Arduino IDE configuration.
- Do not upgrade the ESP32 Arduino Core.
- Do not upgrade LVGL or other libraries.
- Do not modify the display driver or board configuration.
- Preserve the 800 x 480 landscape layout.

## Communication

- Preserve Modbus RTU at 9600 baud, 8N1.
- Preserve sensor node ID 1.
- Preserve relay board ID 10.
- Preserve existing Modbus register mappings.
- Preserve rs485_begin_fresh() and the associated 20 ms delay.

## Persistent storage

- Preserve NVS namespace bgwm.
- Preserve existing NVS keys and stored data compatibility.
- Do not introduce FRAM or change the storage architecture.

## Machine operation

- PUMP 1 and PUMP 2 are independent feed pumps.
- There is no independent electrical high-pressure pump.
- Runtime and production counters operate whenever
  at least one pump is active.
- Automatic production must work with either pump
  or both pumps.
- Automatic shutdown must stop both pumps.
- Preserve existing flushing and alarm functionality
  unless explicitly requested otherwise.

## Safety

- Preserve all existing safety mechanisms.
- Disabled outputs must not be activated by any
  software control path.
- Do not change pressure limits or sensor calibration
  without explicit approval.

## User interface

- Preserve the existing visual design.
- Keep interface text in English.
- Reuse existing graphical assets where possible.

## Workflow

- Keep changes small and focused.
- Work on a separate development branch.
- Explain all modified files and functional changes.
- Report potential regressions and unverified assumptions.
- Never claim successful compilation or hardware testing
  unless actually performed.
- Hardware validation is performed on the user's Ubuntu
  workstation and physical ESP32-S3 controller.
