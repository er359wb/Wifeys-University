# Sample design "clock" (companion of the teacher's clock.zip)

The teacher's sample project for the course project (see
`About_the_Course_Project.md`). The zip itself is not committed (it is
2.4 MB, mostly compiler output, and its report files contain the
author's machine name). This file holds everything needed to analyse
it: the file list, the wiring of every schematic (extracted from the
.bdf files by tracing wire coordinates and wire names) and all VHDL
sources verbatim.

## Project facts (from clock.qsf / clock.flow.rpt)

1. Top-level entity: `clock` (clock.bdf). Created in Quartus II 9.0
   (2012), last opened in Quartus 24.1std Lite.
2. Device: Cyclone EP1C12F324C8. Quartus Prime Lite 25.1 does not
   support the old Cyclone family, so it will ask for a new device
   (her labs used MAX 10 10M50DAF484C7G).
3. Flow summary (2012 build): 93 logic elements, 15 pins.
4. Pins: inputs clk, sa, sb, sc; outputs speaker, seg[0..6],
   sel[0..2]. The .qsf also assigns `choose` and `ring_stop`, which do
   not exist in clock.bdf (leftovers of an alarm version, see unused
   files).

## Files: used vs unused

Used by the top level (clock.bdf): cnt24.bdf, cnt60.bdf (x2),
T74LS160.vhd (inside both counters), freq_divider.vhd, mux2.vhd (x2),
zdbs.vhd, dtsm.vhd, plus Quartus primitives DFF x3, NOT x4, NAND2,
AND2 x2, OR2, VCC.

In the project but NOT placed in clock.bdf: bcd7seg.vhd (BCD7SEG),
compare.vhd, sel_show.vhd, dex2.vhd. In the folder but not in the
project at all: demux2.vhd, show_choice.vhd. Waveform files: clock.vwf,
cnt24.vwf, cnt60.vwf, dtsm.vwf, freq_divider.vwf (old 9.0 format).

## Top level: clock.bdf (instances and wiring)

| Instance | Type | Inputs | Outputs |
|---|---|---|---|
| inst6 | freq_divider | clk <- pin clk | hz1, hz4, hz64, hz512 |
| inst2 | cnt60 (seconds) | clk <- hz1; clr <- inst15.Q | ql -> js[3..0], qh -> js[7..4], tc -> net `cs` |
| inst1 | cnt60 (minutes) | clk <- inst13.Y; clr <- VCC | ql -> jm[3..0], qh -> jm[7..4], tc -> inst18 (NOT) |
| inst | cnt24 (hours) | clk <- inst5.Y | ql -> jh[3..0], qh -> jh[7..4], tc unconnected |
| inst15 | DFF | D <- pin sc, CLK <- hz64 (PRN/CLRN open) | Q -> inst2.clr |
| inst14 | DFF | D <- pin sb, CLK <- hz64 | Q -> inst16 (NOT) |
| inst12 | DFF | D <- pin sa, CLK <- hz64 | Q -> inst21 (NOT) |
| inst16 | NOT | inst14.Q | net `b` -> inst13.S and inst19 |
| inst13 | mux2 (minutes clock) | A <- cs, B <- hz4, S <- b | Y -> inst1.clk |
| inst19 | NOT | b | -> inst17.IN1 |
| inst18 | NOT | inst1.tc (minutes tc) | -> inst17.IN2 |
| inst17 | NAND2 | NOT b, NOT minutes-tc | -> inst5.A (= b OR minutes-tc) |
| inst21 | NOT | inst12.Q | -> inst5.S |
| inst5 | mux2 (hours clock) | A <- inst17, B <- hz4, S <- inst21 | Y -> inst.clk |
| inst7 | zdbs (hourly chime) | mh <- jm[7..4], ml <- jm[3..0], sh <- js[7..4], sl <- js[3..0] | sig500, sig1k |
| inst33 | AND2 | sig500, hz512 | -> inst11 |
| inst34 | AND2 | sig1k, clk | -> inst11 |
| inst11 | OR2 | inst33, inst34 | -> pin speaker |
| inst8 | dtsm (dynamic scan) | clk <- pin clk; h <- jh[7..0], m <- jm[7..0], s <- js[7..0] | seg7out -> seg[6..0], sel -> sel[2..0] |

Bus naming: j = time; jh/jm/js = hours/minutes/seconds; [7..4] = tens
digit (BCD), [3..0] = units digit (BCD).

## cnt24.bdf (hours, modulo-24)

1. inst (units T74LS160): clk <- pin clk; clr, p, t <- VCC; data <- GND;
   count -> ql[3..0]; tc -> inst1.p and inst1.t.
2. inst1 (tens T74LS160): clk <- clk (same pin, by name); clr <- VCC;
   data <- GND; count -> qh[3..0]; tc unconnected.
3. inst6 NAND3: inputs qh[1], ql[1], ql[0] (= 23: tens 0010, units
   0011); output -> ld of both chips AND output pin `tc`.

## cnt60.bdf (minutes / seconds, modulo-60)

1. inst (units T74LS160): clk <- pin clk; clr <- pin clr; p, t <- VCC;
   data <- GND; count -> ql[3..0]; tc -> inst1.p and inst1.t.
2. inst1 (tens T74LS160): clk <- clk; clr <- clr; data <- GND;
   count -> qh[3..0]; tc unconnected.
3. inst5 NAND4: inputs ql[0], ql[3], qh[0], qh[2] (= 59: tens 0101,
   units 1001); output -> ld of both chips AND output pin `tc`.

So the counters' `tc` pin is the NAND output: 0 only at the last value
(23 or 59), 1 otherwise. Same design as her Lab 3 counters.

## Derived values (my working, not stated in the files)

1. freq_divider is a 10-bit counter q on clk. Bit q(n) toggles every
   2^n clk edges, so its frequency is clk / 2^(n+1). The output names
   hz512 = q(0) = clk/2 and hz1 = q(9) = clk/1024 both give clk = 1024
   Hz. Then hz4 = q(7) = 1024/256 = 4 Hz, hz64 = q(3) = 1024/16 = 64 Hz.
2. T74LS160.vhd: clr and ld are active-low and synchronous (checked
   inside rising_edge(clk)); priority clr > ld > count; tc = 1 at 9
   when p = t = clr = 1.

## VHDL sources (verbatim)

### T74LS160.vhd

```vhdl
LIBRARY ieee;
--LIBRARY generics;
USE ieee.std_logic_1164.ALL;
USE ieee.std_logic_unsigned.ALL;
--USE generics.components.ALL;

entity T74LS160 is
      Port (     clk : In      std_logic;
                 clr : In      std_logic;
                data : In      std_logic_vector(3 downto 0);
                   p : In      std_logic;
                   t : In      std_logic;
				  ld : In      std_logic; 	
			   count : buffer  std_logic_vector(3 downto 0);	
                  tc : Out     std_logic );
end T74LS160;

architecture BEHAVIORAL of T74LS160 is

   begin 
	 tc<='1' when (count="1001" and p='1' and t='1' and clr='1') else '0'; 
     process(clk,clr,p,t,ld)
       begin
         if(rising_edge(clk)) then
		    if(clr='1') then
  				if(ld='1') then
					if(p='1') then
						if(t='1') then 
							if(count="1001") then
	 							count<="0000";
							else
								count<=count+1;
							end if;
						else
							count<=count;
						end if;
					else
						count<=count;
					end if;
				else
					count<=data;
				end if;
			else
				count<="0000";
			end if;
		end if;
    end process;
end BEHAVIORAL;
```

### freq_divider.vhd

```vhdl
LIBRARY ieee;
USE ieee.std_logic_1164.ALL;
USE ieee.std_logic_unsigned.ALL;
entity freq_divider is
  port(clk:in std_logic;
       hz1,hz4,hz64,hz512:out std_logic);
end freq_divider;
architecture BEHAVIORAL of freq_divider is
  signal q:std_logic_vector(9 downto 0);
  begin
    process(clk)
    begin
      if(rising_edge(clk)) then
        q<=q+1;
      end if;
    end process;
    hz1<=q(9);
    hz4<=q(7);
    hz64<=q(3);
    hz512<=q(0);
  end BEHAVIORAL;
    
```

### mux2.vhd

```vhdl
LIBRARY ieee;
USE ieee.std_logic_1164.ALL;
entity mux2 is
  port(A,B,S:IN std_logic;
       Y:OUT std_logic);
end mux2;
architecture BEHAVIORAL of mux2 is
begin
  y<=A when S='0' else B;
end BEHAVIORAL;
```

### zdbs.vhd

```vhdl
LIBRARY ieee;
USE ieee.std_logic_1164.ALL;
USE ieee.std_logic_unsigned.ALL;
entity zdbs is
  port(mh,ml,sh,sl:in std_logic_vector(3 downto 0);
       sig500,sig1k:out std_logic);
end zdbs;
architecture behave of zdbs is
begin
  sig500<='1' when mh=5 and ml=9 and sh=5 and (sl=0 or sl=2 or sl=4 or sl=6 or sl=8) else '0';
  sig1k<='1' when mh=0 and ml=0 and sh=0 and sl=0 else '0';
end behave;
```

### dtsm.vhd

```vhdl
LIBRARY ieee;
USE ieee.std_logic_1164.ALL;
USE ieee.std_logic_unsigned.ALL;

entity dtsm is
  port(clk:in std_logic;
       h,m,s:in std_logic_vector(7 downto 0);
       seg7out:out std_logic_vector(6 downto 0);
       sel:out std_logic_vector(2 downto 0));
end dtsm;

architecture behave of dtsm is
signal key:std_logic_vector(3 downto 0);
signal sel1:std_logic_vector(2 downto 0);

begin
  p1:process(clk)
    begin
      if rising_edge(clk) then
        if sel1=5 then
           sel1<="000";
        else 
          sel1<=sel1+1;
        end if;
      end if;
  end process p1;
  
  p2:process(sel1,s,m,h)
     begin
       case sel1 is
         when "101"=>key<=s(3 downto 0);
         when "100"=>key<=s(7 downto 4);
         when "011"=>key<=m(3 downto 0);
         when "010"=>key<=m(7 downto 4);
         when "001"=>key<=h(3 downto 0);
         when "000"=>key<=h(7 downto 4);
         when  others => key<="XXXX";
       end case;
     end process p2;
     
  p3:process(key)
       begin
       case  key  is
          when  "0000" => seg7out <="0111111";  --g to a
          when  "0001" => seg7out <="0000110";
          when  "0010" => seg7out <="1011011";
          when  "0011" => seg7out <="1001111";
          when  "0100" => seg7out <="1100110";
          when  "0101" => seg7out <="1101101";
          when  "0110" => seg7out <="1111101";
          when  "0111" => seg7out <="0000111";
          when  "1000" => seg7out <="1111111";
          when  "1001" => seg7out <="1101111";
          when  others => seg7out <="XXXXXXX";
       end  case;
     end process p3;
  sel<=sel1;
  end behave;
         
         
         
         
         
  
```

### bcd7seg.vhd

```vhdl
LIBRARY ieee;
USE ieee.std_logic_1164.ALL;
USE ieee.std_logic_unsigned.ALL;

entity BCD7SEG is
      Port ( b_input : In    std_logic_vector(3 downto 0);
                  --EN : In    std_logic;
           b7_output : Out   std_logic_vector(6 downto 0));
end BCD7SEG;

architecture BEHAVIORAL of BCD7SEG is

   begin
     
     WITH b_input SELECT
       b7_output <= "1111110" WHEN "0000",
     				"0110000" WHEN "0001",
     				"1101101" WHEN "0010",
     				"1111001" WHEN "0011",
     				"0110011" WHEN "0100",
					"1011011" WHEN "0101",
					"1011111" WHEN "0110",
					"1110000" WHEN "0111",
					"1111111" WHEN "1000",
					"1111011" WHEN "1001",
  					"1001111" WHEN others; --others, show"Error"

end BEHAVIORAL;
```

### compare.vhd

```vhdl
LIBRARY ieee;
USE ieee.std_logic_1164.ALL;
USE ieee.std_logic_unsigned.ALL;
entity compare is
  port(ring_stop:in std_logic;
       jh,jm,nh,nm:in std_logic_vector(7 downto 0);
       ring_out:out std_logic);
end compare;
architecture behave of compare is
  begin
    process(ring_stop,jh,jm,nh,nm)
      begin
        if ring_stop'event and ring_stop='1' then
          ring_out<='0';
        end if;
        if (jh=jm) and (nh=nm) and (ring_stop='0') then
          ring_out<='1';
        else 
          ring_out<='0';
        end if;
    end process;
  end behave;
```

### sel_show.vhd

```vhdl
LIBRARY ieee;
USE ieee.std_logic_1164.ALL;
USE ieee.std_logic_unsigned.ALL;
entity sel_show is
  port(jh,jm,nh,nm:in std_logic_vector(7 downto 0);
       sel:in std_logic;
       oh,om:out std_logic_vector(7 downto 0));
end sel_show;
architecture behave of sel_show is
  begin
    oh<=jh when sel='0' else nh;
    om<=jm when sel='0' else nm;
  end behave;
```

### dex2.vhd

```vhdl
library ieee;
use ieee.std_logic_1164.all;
entity dex2 is
  port(sel,data:in std_logic;
       o1,o2:out std_logic);
end dex2;
architecture behave of dex2 is
  begin
    process(sel,data)
      begin
        if sel='0' then
          o1<=data;
          o2<='0';
        else 
          o2<=data;
          o1<='0';
        end if;
      end process;
  end behave;
```

### demux2.vhd

```vhdl
library ieee;
use ieee.std_logic_1164.all;
entity demux2 is
  port(sel,data:in std_logic;
       o1,o2:out std_logic);
end demux2;
architecture behave of demux2 is
  begin
    process(sel,data)
      begin
        if sel='0' then
          o1<=data;
        else 
          o2<=data;
        end if;
      end process;
  end behave;
```

### show_choice.vhd

```vhdl
LIBRARY ieee;
USE ieee.std_logic_1164.ALL;
USE ieee.std_logic_unsigned.ALL;


entity show_choice is
      Port (      hh : In    std_logic_vector(3 downto 0);
                  hl : In    std_logic_vector(3 downto 0);
                  mh : In    std_logic_vector(3 downto 0);
                  ml : In    std_logic_vector(3 downto 0);
                  sh : In    std_logic_vector(3 downto 0);
                  sl : In    std_logic_vector(3 downto 0);
                 sel : In    std_logic_vector(5 downto 0);
              bcdout : Out   std_logic_vector(3 downto 0)
);
end show_choice;

architecture BEHAVIORAL of show_choice is

   begin
     WITH sel SELECT
     	  bcdout <= sl WHEN "000001",
     				sh WHEN "000010",
     				ml WHEN "000100",
     				mh WHEN "001000",
				hl WHEN "010000",
				hh WHEN "100000",
				"0000" when others;
     

end BEHAVIORAL;
```

