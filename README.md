# APB-Based SPI — Design & Verification

## Project Overview

Verified an APB-based SPI controller using SystemVerilog and UVM to validate register access, reset behavior, and SPI data transmission and reception.

## Key Features Verified

- Verified APB read and write transactions.
- Checked reset values of control, configuration, baud-rate, and status registers.
- Verified SPI data transmission and reception.
- Tested SPI clock polarity (CPOL) and clock phase (CPHA) configurations.
- Checked expected and actual data using a scoreboard.
- Verified register access and data handling through the APB interface.

## Verification Methodology

- Developed a UVM-based testbench using sequencer, driver, monitor, and scoreboard components.
- Created multiple test cases for reset, register access, and SPI data transfer.
- Used scoreboard checking to detect data mismatches.
- Implemented functional coverage to track verification scenarios.
- Debugged simulation issues and analyzed coverage reports.

## Tools Used

- SystemVerilog
- UVM
- QuestaSim
- VCS
- Linux

## Test Results

- Number of test cases: 10
- Functional coverage: 80% 

## How to Run

1. Open the simulation directory.
2. Compile the RTL and UVM testbench using the provided simulation scripts.
3. Run the required test case.
4. Review simulation logs for errors and scoreboard results.
5. Generate and analyze the functional coverage report.
