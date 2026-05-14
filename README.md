#include<iostream>
using namespace std;
//function overloading
class Demo{
    public:
    int add(int a,int b){
        return a+b;
    }
    int add(int a,int b,int c){
        return a+b+c;
    }
    double add(double a,double b){
        return a+b;
    }
};
//operator overloading
class Complex{
    public:
    int real,imag;
    Complex(int r=0,int i=0){
        real = r;
        imag = i;
    }
    Complex operator+(Complex c){
        return Complex(real+c.real,imag+c.imag);
    }
    void display(){
        cout<<real<<"+"<<imag<<"i";
    }
};
int main(){
    Demo d;
    cout<<"Function Overloading:\n";
    cout<<"Add 2 integers:"<<d.add(10,20)<<endl;
    cout<<"Add 3 integers:"<<d.add(10,20,30)<<endl;
    cout<<"Add 2 doubles:"<<d.add(5.5,4.5)<<endl;
    Complex c1(2,3),c2(4,5);
    Complex c3 = c1+c2;
    cout<<"\nOperator Overloading:\n";
    cout<<"Sum of complex numbers:";
    c3.display();
    cout<<endl;
    return 0;
}
