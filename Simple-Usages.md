##### Get Started with UPSimulator
Java 1.8+ is required to run UPSimulator.  
Run this software by using

```
java -jar UPSimulator.jar
```
or double click the UPSimulator.jar if you have linked jar file to JAVA.

##### The code skeleton
```
// Membrane Class Definitions
Membrane M{// A membrane class named M
	// Objects
	// Rules
	// Submembranes
    // Properties
}

Environment{// This is the skin membrane or environment
	// Objects
	// Rules
	// Submembranes
    // Properties
    Membrane M m[1]{//A submembrane: an instance of M named m[1]
    	// Objects
    	// Rules
    	// Submembranes
    	// Tunnels
        // Properties
    }
}
```

##### Structure
**Cell-like**
```
// Membrane Class Definitions
Membrane M{
	// Objects
	// Rules
	// Submembranes
    // Properties
}

Environment{
    Membrane M m[1]{
    	// Objects
    	// Rules
    	// Submembranes
        // Properties
        Membrane M m[2]{
            // Objects
            // Rules
            // Submembranes
            // Properties
        }
    }
    Membrane M m[4]{
        // Objects
        // Rules
        // Submembranes
        // Properties
    }
}
```


**Tissue-like or Neural-like**
```
// Membrane Class Definitions
Membrane M{
    // Objects
    // Rules
    // Properties
}

Environment{
    Membrane M m[1]{
        // Objects
        // Rules
        // Tunnels
        // Properties
        Tunnel m[2];
    }
    Membrane M m[2]{
        // Objects
        // Rules
        // Tunnels
        // Properties
        Tunnel m[1];
    }
}
```

##### Properties
Syntax:<br>
Property **name**=**value** (, **name**=**value**)*;

++**name:**++<br>
a b c d ...<br>
polarity ...<br>

**++value:++**
a b c d ...<br>
p1 p2 p3 ...<br>
0 1 2 ...<br>
0 - + ...<br>
```
Membrane M{

}

Environment{
    Membrane M m[1]{
        Property polarity=0;
    }
}
```

##### Objects or Spikes

```
Membrane M{
    // one object named start, one named end, and three objects named p[1]
    Object  start, end, p[1]^3;
}

Environment{
    Membrane M m[1]{
        // one object named f, one named g, and three objects named p[1]
        Object  f, g, p[1]^3;
        
        // Total: start, end, f, g, p[1]^6
    }
}
```


##### Rules

Syntax:

Rule **name** (**dimension**)* = (**property_condition**)* (**object_condition**)+ -> (**property_result**)* (**object_result**)* (**other_result**)*  (| (**additional_condition**)+ )? (**priority_condition**)?;

**++name++**:<br>
r1 r2 r3 ...<br>
r_create r_dissolve r_divide ...<br>

**++dimension++**:<br>
[1] [2] [3] ...<br>
[i] [j] [k] ...<br>
[i+1] [i-j] [i*j] ...

**++property_condition++** or **++property_result++**:<br>
<p1> <p2> <p3> ...<br>
<0> <+> <-> ...<br>
<polarity=0> <polarity=+> <polarity=-> ...<br>

**++object_condition++** or **++object_result++**:<br>
a b c ...<br>
a^1 b^2 c^3 ...<br>
a[1]^2 b[2]^3 c[4]^10 ...<br>
a[i]^1 a[j]^2 a[i+j]^3 ...<br>
***object_condition only:***<br>
++from outter membrane:++ out{ a^2 b[1] c[i] }<br>
++from inner membrane:++ in.m[1]{ a^2 b[1] c[i] }<br>
++from neighbour membrane:++ go.m[1]{  a^2 b[1] c[i] }<br>
***object_result only:***<br>
++To outter membrane:++ <br>
(a^2, out) (a[1]^2, out) (a[i]^2, out)<br>
++To Inner membrane:++<br>
(a^2, in all) (a^2, in random) <br>
(a^2, in m) (a^2, in m[1]) (a^2, in m[i]) ...<br>
++To neighbour membrane:++ <br>
(a^2, go all) (a^2, go random) <br>
(a^2, go m) (a^2, go m[1]) (a^2, go m[i]) ...<br>

**++other_result++**:<br>
***Dissolution :***<br>
dissolve dissolve(all)<br>
***Division :***<br>
divide( { b[i]^2 } , { f[i]^3 } )<br>
divide( { <p1> b[i]^2 } , { <p2> f[i]^3 } )<br>
***Creation :***<br>
M:m[1]{ b[2] }<br>
M:m[i]{ b[i] }<br>

**++additional_condition++**:<br>
*Promoter* : @a @a[1] @a[i] ...<br>
*Inhibitor* : !a !a[1] !a[i] ...<br>
*BooleanCondition* : <br>
i\==1 i\==j i\==(j+1) ...<br>
i!=1 i!=j i!=(j+1) ...<br>
i<=1 i<=j i<=(j+1) ...<br>

**++priority_condition++**:<br>
,1 ,2 ,3 ...

```
Membrane M{
    Rule r1 = a -> ;
    Rule r1 = a -> b;
    Rule r2 = a^2 -> b^3;
    Rule r3 = a -> b | @d;
    Rule r4 = a -> b | !d ,1;
    
    Rule r5[i] = a[i] -> b[i];
    Rule r6[j] = a[j] -> b[j] ,2;
    Rule r7[i] = a[i] -> b[i] | i!=3 @d;
    
    Rule r8= a -> M:m[1]{ a };
    Rule r9[i]= a[i] -> M:m[i]{ a };
    Rule r10= a -> dissolve;
    Rule r11= a -> divide( { b^3 } , { a } );
}

Environment{
    Membrane M m[1]{
        Rule r12[i][j] = a[i] -> b[i] | @d;
    }
}
```
