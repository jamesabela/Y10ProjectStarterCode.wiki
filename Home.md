# Sample Code

To get you started with making your Python Revision games, I have included 2 sets of lists.

## Glossary
The first set of  data is a glossary. It includes both the keywords and the meanings.  It's easy enough to sync two lists. Here is an example

    My_list1 = ["Fish","bread","pen"]
    My_list2 = ["Chips","butter","paper"]

    for i in range (len(My_list1)):
        print(My_list1[i]," & ",My_list2[i])

See the code at: [Glossary Starter Code](https://github.com/jamesabela/Y10ProjectStarterCode/blob/master/glossarylist.py)

## Processes 

You can make your own game based on processes that a computer does using the process lists.

To choose a random list you can use: 

    import random
    rand_choose = random.randint(0,4)
    if rand_choose == 0: print(ARQ)
    elif rand_choose == 1: print(ARQ)
    elif rand_choose == 2: print(QRCode)
    elif rand_choose == 3: print(barcode)
    elif rand_choose == 4: print(Microphone)

You can also shuffle a list for people to reorder using:
    random.shuffle()
So if you want to shuffle the ARQ list you would use: `random.shuffle(ARQ)`


See the code at: [Processes Starter Code](https://github.com/jamesabela/Y10ProjectStarterCode/blob/master/orderedlists.py)

## Random
To make a fun game you are going to need the random module. Learn more about it at:
[Random Tutorial](http://pythonchallenges.weebly.com/random.html)