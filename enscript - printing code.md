```
# A4, single column, fancy-header
enscript -1G \
         --line-numbers \
         --media=A4 \
         --highlight=verilog \
         -o - \
         rtl/Memory_Ctrl.sv \
         | ps2pdf - Memory_Ctrl.pdf
```
