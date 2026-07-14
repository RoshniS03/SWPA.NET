using System;

class Calculator
{
    public delegate void Operation(int a, int b);

    public void Add(int a, int b)
    {
        Console.WriteLine("Addition = " + (a + b));
    }
    public void Subtract(int a, int b)
    {
        Console.WriteLine("Subtraction = " + (a - b));
    }
    public void Multiply(int a, int b)
    {
        Console.WriteLine("Multiplication = " + (a * b));
    }
    public void Divide(int a, int b)
    {
        if (b != 0)
            Console.WriteLine("Division = " + (a / b));
        else
            Console.WriteLine("Cannot divide by zero.");
    }
    static void Main(string[] args)
    {
        Calculator obj = new Calculator();
        Operation op;

        op = obj.Add;
        op(20, 10);

        op = obj.Subtract;
        op(20, 10);

      op = obj.Multiply;
        op(20, 10);

        op = obj.Divide;
        op(20, 10);
        
    }
}
