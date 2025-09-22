class employee1():
  def __init__(self,name,age,salary):
     self.name=name
     self.age=age
     self.salary=salary
class employee2():
    def __init__(self,name,age,salary,id):
        self.name = name
        self.age = age
        self.salary=salary
        self.id=id
class childemployee(employee1,employee2):
    def __init__(self,name,age,salary,id):
        self.name = name
        self.age = age
        self.salary = salary
        self.id = id
emp1 = employee1("varshitha",18,2000)
emp2 = employee2("myth",19,6000,22)
print(emp1.name)
print(emp2.name)
print(emp1.age)
