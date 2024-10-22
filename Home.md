- in SystemVerilog,

  - in the run time:  vsim top

            - if we use the + means its a user define argument(through $values$plusargs)

        ex:

               module tb;
               integer a[3:0];
               integer seed,i;
               
                  initial begin
                     $valu$plusargs("seed=%d",seed);
                     for(i=0;i<4;i=i+1)begin
                           a[i] = $random(seed);
                           $display("a[%d]=$d",i,a[i]);
                     end
                  end
                endmodule

         in run.do file:
             
             vlog tb.v
             vsim tb +seed+191872
             run -all


            - if we use the - means it automatically reads from the tool(-sv_seed 12336)

         ex:

               module tb;
               integer a[3:0];
               
                  initial begin
                     for(int i=0;i<4;i++)begin
                           a[i] = $random(seed);
                     end
                  end
                endmodule

         in run.do file:
             
             vlog tb.v
             vsim -sv_seed 191872 tb
             run -all


- Advantage of SV over Verilog:
     
    assume an example in Verilog,
           
             module top;
             integer A[3:0], b[4:0], c,d;
             integer s,i,j;
             initial begin
                 c = 10;
                 d = 12;
                 for(i = 0; i<4; i=i+1)
                      if(s == A[i]) match_flag = 1;
                 for(j = 0; j<5; j=j+1)
                      if(s == B[j]) match_flag = 1;
                 if(s == c or s == d) matching_flag = 1;
             end

     similarly in SystemVerilog
                
            initial begin
                if( a inside {A,B,c,d})
                    flag_match = 1;
       
     - As in the above example, the line code decreased, and more constructs in SystemVerilog made working on the project easier.
     - spending a lot of time on testcase development.
     - less time on the testbench development.6rc
     - Sv and UVM will help us with this.

---
- Verilog only support static datatypes

