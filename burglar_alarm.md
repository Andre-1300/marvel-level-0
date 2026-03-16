# Simulating a Burglar Alarm System Digitally

A burglar alarm is a simple but practical digital system. It detects unauthorized entry and alerts the user using a buzzer or LED. Digitally simulating a burglar alarm helps us understand **logic gates, Boolean expressions, and circuit design** without building a physical circuit.

---

## Inputs and Outputs

| Input/Output | Symbol | Values | Meaning                     |
|--------------|--------|--------|-----------------------------|
| Door         | D      | 0/1    | 0 = Closed, 1 = Open       |
| Key          | K      | 0/1    | 0 = Not Pressed, 1 = Pressed |
| Alarm        | A      | 0/1    | 0 = OFF, 1 = ON            |

---

## Truth Table

| D | K | A | Condition                               |
|---|---|---|-----------------------------------------|
| 0 | 0 | 0 | Door closed, No key                     |
| 0 | 1 | 0 | Door closed, Key pressed                |
| 1 | 0 | 1 | Door open, Key not pressed → Alarm ON  |
| 1 | 1 | 0 | Door open, Key pressed → Authorized, Alarm OFF |

**Explanation:**  
- Alarm triggers only when the door is open and the key is not pressed.  
- All other combinations → Alarm = 0.

---

## Karnaugh Map and Boolean Expression

| D\K | 0 | 1 |
|-----|---|---|
| 0   | 0 | 0 |
| 1   | 1 | 0 |

**Simplified Boolean Expression:**  
\[
A = D \cdot K'
\]

- **D · K'** = Door AND NOT Key  
- Alarm triggers only when **door is open** and **key is not pressed**.

---

## Logic Circuit Design

**Components needed:**  
- 1 NOT Gate → invert Key input  
- 1 AND Gate → combine Door and NOT Key  
- Input switches → Door and Key  
- Output → LED or buzzer

### ASCII Circuit Diagram
   Door (D) --------+
                    AND ----> Alarm (A)
   Key (K) ---|> NOT

**Working Principle:**  
1. Key input passes through a **NOT gate**.  
2. NOT Key output and Door input go into **AND gate**.  
3. Alarm triggers only if **Door = 1 AND Key = 0**.
