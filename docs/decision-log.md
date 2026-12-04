# Decision Log: Vision Module 

## Template

```
### D-000: Short title
- Date:
- Status:
- Decision:
- Alternatives rejected:
- Reasoning:
- Source: (datasheet name, page/table, app note)
- Revisit if:
```

---

### D-001: USE STM32H723ZGT6
- Status: Decided
- Decision: H723, LQFP144, bought from LCSC (Digi-Key had no stock).
- Alternatives rejected: cheaper MCUs
- Reasoning: cheaper parts compromised performance
- Revisit if: LCSC stock or price changes before ordering.

### D-002: DVP camera (OV2640 24-pin FFC), not SPI module
- Status: Decided
- Decision: OV2640 module with flex 24-pin FFC connector used
- Alternatives rejected: SPI "Mini 2MP" module with FIFO chip.
- Reasoning: routing of DCMI and to have entire camera system on board
- Revisit if: the bought module's pinout differs.

### D-003: DVDD supply value
- Status: Provisional
- Decision: use adjustable LDO (ETA5050V0S2F) to cover 1.2V and 1.3V DVDD.
- Alternatives: using fixed LDOs with same pinout.
- Reasoning: sensor datasheet DC table says 1.14-1.26 V but sources were competing.
- Source: OV2640 preliminary datasheet, Aliexpress vendor module characteristics.
- Revisit if: sensor fails to start on the bench.

### D-004: Power input OR-ing with two Schottky diodes
- Status: Decided
- Alternatives rejected: LM66100 ideal diode (overkill for basic system).
- Reasoning: Simplify system with 0.6-0.8V drop being negligable for input of 3.3V buck.
- Revisit if: USB-only power is marginal on the bench.

### D-005: External SDRAM and Flash
- Status: Decided
- Decision: Use the W9825G6KH-6 SDRAM and W25Q128JVSIQ Flash on the board
- Reasoning: Additional RAM for image frame buffers and flash for any non-volatile data

### D-006: USB (internal FS PHY, device only)
- Status: Decided
- Decision: USB FS for v0.1. 
- Reasoning: Simplicity, performance will be traded in effort to reduce complexity.

### D-007: Board to not embed any additional peripherials
- Status: Decided
- Decision: Breakout USART2 for communication, I2C4 for extra peripherials externally
- Reasoning: Keep v0.1 lean. Any additional processing can be handled externally.

### D-008: SDRAM placed on bottom under MCU
- Status: Provisional
- Decision: Place SDRAM underneath the MCU
- Reasoning: Reduce number of cross-board traces
