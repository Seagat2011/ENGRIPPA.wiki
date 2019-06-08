The Program Status Register (PSR) or Condition Code Register (CCR) is an extensible register which contains information about the state of the processor.

Sample register flags

(P)arity - even or odd register value<br> 
(Z)ero - zeroed register contents<br>
(C)arry - full carry<br>
(A)uxillary Carry - half word carry<br>
(O)verflow - Carry out of full add<br>
(T)rap - user set <br>
(I)nterrupt - system set | user set<br>
(S)upervisor - register operating mode<br>

'P.C.O.A.T.Z.I.S'<br>
'0.0.0.0.0.0.0.0'

Say, we wish to add a (M)ersienne prime flag to test for Mersienne primes, which are primes matching (2^n)+1 or (2^n)-1

'P.C.O.A.T.Z.I.S.M'<br>
'0.0.0.0.0.0.0.0.0'

```javascript 
  let tt000 = {
    lhs:`[ num, doubled:2, add:'+', num:1 ]`,
    rhs:`{ prime:true }`
  }

  let tt001 = {
    lhs:`[ num, doubled:2, minus:'-', num:1 ]`,
    rhs:`{ prime:true }`
  }
```

Any input which matches this pattern will return prime as the rhs

```javascript 
  let PSR = [
    Parity ? 1 : 0,
    Carry ? 1 : 0,
    Overflow ? 1 : 0,
    Auxiliary ? 1 : 0,
    Trap ? 1 : 0,
    Zero ? 1 : 0,
    Interrupt ? 1 : 0,
    Supervisor ? 1 : 0,
    Mersienne ? 1 : 0
  ].join('')
```