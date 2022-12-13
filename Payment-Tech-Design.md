Stripe is a fully intergrated suite of payments products. I refer to the documentation here (Custom payment): https://stripe.com/docs/payments/quickstart.

Stripe bring three benefits:
1. Accept payments easily
1. Move money globally 
1. Scale globally 

In our web application, there are three payment scenarios:
1. Successful payment. If all your input is correct and valid and stripe can successfully process it, you will be redirected to the Payment Done webpage.
2. Authentication with 3D Secure and PINs. If the card need authentication, just finish the authentication and you will be redirected to the Payment Done webpage.
3. Card errors due to declines, fraud, or invalid data. If there's something wrong with your card information or card (eg. insufficient fund of credit card), you will beredirected to the Payment Fail webpage.


