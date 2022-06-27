The self-servicing ATM app is going to emulate what an ATM should do when you walk into your bank and
use the ATM. Most problems with the ATM today are that ATMs now do not follow Atomicity. Most
ATMs when a failure happens will reflect the transaction on the account but not on the ATM.
This is most common in withdrawals where a customer would take out money and towards the
end, there would be a system failure, the money will never dispense, and the money will
reflect towards the account that the money has been taken out when it really wasn’t. We are
here to emulate an ATM and make sure this problem does not happen so your company can
have less angry customers when this error happens.