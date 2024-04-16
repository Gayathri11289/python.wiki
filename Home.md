Welcome to the python wiki!
Python Password generator program:

import random
letter="a,b,c,d,e,f,g,h,i,j,k,l,m,n,o,p,q,r,s,t,u,v,w,x,y,z,A,B,C,D,E,F,G,H,I,J,K,L,M,N,O,P,Q,R,S,T,U,V,W,X,Y,Z"
letters=letter.split(',')
symbol="!,@,#,$,%,^,&,*,(,)"
symbols=symbol.split(',')
number="1,2,3,4,5,6,7,8,9,0"
numbers=number.split(',')
password_list=[]
n_letters=int(input("Enter the no_of letters"))
n_symbols=int(input("Enter the no_of symbols"))
n_numbers=int(input("Enter the no_of numbers"))
for i in range(n_letters):
    char=random.choice(letters)
    password_list+=char
for i in range(n_symbols):
    char=random.choice(symbols)
    password_list+=char
for i in range(n_numbers):
    char=random.choice(numbers)
    password_list+=char
print(password_list)
random.shuffle(password_list)
print(password_list)
password=""
for i in password_list:
    password+=i
print(password)
