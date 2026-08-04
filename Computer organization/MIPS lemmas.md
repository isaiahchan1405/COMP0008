## Branching Far Away
 - beq $s0, $s1, L1 can be replaced with the below if L1 is at a further address
 - bne $s0, $s1, L2  
 j L1  
 L2: