Welcome to the Python-Ansar wiki!

## Summery: <br>

Connect your application to Iran Bank Ansar payment gateway <br>

## Install?
1- Download this package from main page and run : `python setup.py install` <br>
2- sudo pip install pyansar


## Methods : <br>
1- reverse_transaction <br>
2- logout <br>
3- verify <br>
4- settlement <br>

## Where is reserve id? (payment_token??) <br>
In this gateway there is ***NO*** payment_token! Just post user with data to bank page <br>

## Usage : 
After user payment, on your post back page : 
`from PyAnsar.API import AnsarAPI`<br>
`api = AnsarAPI('username', 'password')`<br>
POST data contains the keys <br>
`res = api.verify('bank_reference_number')`<br>
**res[0]** => True or False: Shows if the payment was success <br>
**res[1]** => Touple: (amount, bank_ref_code) <br>

### When Should I Reverse?
If the amount of paid price was not equal to invoice price you can reverse transaction. <br>
`reverse_transaction(amount, ref_num, rev_num)`

saeed auditore


