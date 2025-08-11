```verilog
module jk_ff_rst_n_pos (input wire j,k,clk,rst_n,
                        output reg q,
                        output wire q_bar);
  
  always@(posedge clk) begin
    
  if(rst_n == 0)
    q <= 1'b0;
  else case({j,k})
    2'b00 : q <= q;
    2'b01: q <= 1'b0;
    2'b10: q <= 1'b1;
    default: q <= ~q;
  endcase
  end
  assign q_bar = ~q;  
endmodule

module select_up_down ( input wire q, q_bar, up,
                        output wire njk);
  assign njk = up ? q : q_bar;
endmodule

module N_bit_sync_rst_n_pos_up_down_counter #(parameter N=4) (input wire j,k,clk,rst_n,up,
                                                              output wire [N-1:0]q ,q_bar);
  wire [N-1:0] njk;
  
  jk_ff_rst_n_pos jk0 (j,k,clk,rst_n,q[0],q_bar[0]);
  generate
  genvar i;
  for(i=1; i<N; i=i+1) begin
    select_up_down sel (&q[i-1:0],&q_bar[i-1:0],up,njk[i-1]);
    jk_ff_rst_n_pos jk (njk[i-1],njk[i-1],clk,rst_n,q[i],q_bar[i]);
  end
  endgenerate
endmodule
  
