The Program Status Register (PSR) or Condition Code Register (CCR) is an extensible register which contains information about the state of the processor.

Sample register flags

(P)arity - even or odd register value 
(Z)ero - zeroed register contents
(C)arry - full carry
(A)uxillary Carry - half word carry
(O)verflow - Carry out of full add
(T)rap - user set 
(I)nterrupt - system set | user set
(S)upervisor - register operating mode

'P.C.O.A.T.Z.I.S'
'0.0.0.0.0.0.0.0'

Say, we wish to add a (M)ersienne prime flag to test for Mersienne primes, which are primes matching (2^n)+1 or (2^n)-1

'P.C.O.A.T.Z.I.S.M'
'0.0.0.0.0.0.0.0.0'

'''javascript 
  let tt000 = {
    lhs:'{ num, dup:2, add:1, num:1}'
    rhs:'{ prime:true }'
  }
'''