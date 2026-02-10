### Calculator.py





import tkinter as tk



r =tk.Tk()

v=tk.IntVar()



r.geometry("400x400")

label=tk.Label(r,text="Welcome to Calculator")

label.pack()



tk.Label(r,text="What would you like to do").pack()

tk.Radiobutton(r,text="Addition",value=1,variable=v).pack()

tk.Radiobutton(r,text="Substraction",value=2,variable=v).pack()

tk.Radiobutton(r,text="Multiplication",value=3,variable=v).pack()

tk.Radiobutton(r,text="Division",value=4,variable=v).pack()



num1=tk.Spinbox(r,from\_=1,to=10000000000000000000);

num1.pack()

num2=tk.Spinbox(r,from\_=1,to=10000000000000000000);

num2.pack()



final=tk.Label(r,text="")

final.pack()



def Calculate():

&nbsp;   n1=int(num1.get())

&nbsp;   n2=int(num2.get())

&nbsp;   op=v.get()



&nbsp;   if op == 1:

&nbsp;       result = n1 + n2

&nbsp;   elif op == 2:

&nbsp;       result = n1 - n2

&nbsp;   elif op == 3:

&nbsp;       result = n1 \* n2

&nbsp;   elif op == 4:

&nbsp;       result = n1 / n2

&nbsp;   else:

&nbsp;       result = "Select operation"

&nbsp;       

&nbsp;   final.config(text="Result: " + str(result))



tk.Button(r, text="Calculate", command=Calculate).pack()



r.mainloop()

