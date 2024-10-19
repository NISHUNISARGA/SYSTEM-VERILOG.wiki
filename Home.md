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

         in sun.do file:
             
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

         in sun.do file:
             
             vlog tb.v
             vsim -sv_seed 191872 tb
             run -all