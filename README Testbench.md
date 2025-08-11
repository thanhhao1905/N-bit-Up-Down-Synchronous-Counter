```verilog
`timescale 1ns/1ps
module tb_N_bit_rst_n_pos_up_down_counter;
  parameter N=4;
  
  reg j,k,clk,rst_n,up;
  wire [N-1:0] q ,q_bar;
  
  N_bit_sync_rst_n_pos_up_down_counter #(N) DUT (j,k,clk,rst_n,up,q,q_bar);
  
  always #2 clk = ~clk;
  initial begin
    $monitor("time=%0t, j=%b, k=%b, clk=%b, rst_n=%b, up=%b | q=%b | q_bar=%b",$time,j,k,clk,rst_n,up,q,q_bar);
    
    clk=0; rst_n=0; j=0; k=0; up=1;
    
     #3 rst_n=1; j=1 ; k=1;
    #50;
    
    rst_n=0; j=1; k=1;
    #10;
    
    rst_n=1;j=0;k=0;
    #10;
    
    rst_n=1; j=1; k=1; up=0;
    #50;
    
    $finish;
  end
  
  initial begin
    $dumpfile("dump.vcd");
    $dumpvars;
  end
endmodule

    
    
