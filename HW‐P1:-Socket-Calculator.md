# HW-P1: Socket Calculator

## 1. Overview
This project implements a TCP-based client-server calculator.
The server supports multi-client connections using ThreadPool and Runnable.

## 2. Protocol Specification
### Request
<operaton> <operand1> <operand2>
bye

### Response
value=<result>
Incorrect: <error_code>

## 3. Example
add 10 20
value=30
div 5 0
Incorrect: div_by_zero

## 4. System Architecture
Client <-> Server(ThreadPool, Runnable)
