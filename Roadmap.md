# Roadmap / Feature list

## Companies

Companies use the Sponge economy plugin to manage finances.

A virtual bank account is created for the company, to hold their assets. 

Related Commands:
`/c info`
 - Shows information of company using Pagination service.

Info includes:

Pagination Title: companyName  
  
`CEO:<CEO>`  
`Company Value: $<value>`  
`Stocks: <stockAmt>`  
`Managers: <player, player, player...>`  
`Employees: <player, player, player...>`  


## Employees
  
`/c user <player>`  

Pagination Title: Player Name  
  
`Company: <companyName or None>`  
`Position: <CEO/Manager/Employee>`  
`Balance: <personalBalance>`  
`Portfolio: `  
`<companyName - playerStockAmt - stockPercentage, `  
`companyName - playerStockAmt - stockPercentage, `  
`companyName - playerStockAmt - stockPercentage...>`  

## Stocks  

Each company starts with 1 stock, `total stock value = companyValue`  
For each milestone, company stocks double.  
`stockValue = companyValue ÷ stockAmt`  


## Portfolio 

Your stock portfolio list all Companies you have stocks in, the amount and what % of the company you own

`/c portfolio` alias `/c port`  
  
Pagination title: Portfolio  
  
`companyName - playerStockAmt - stockPercentage `  
`companyName - playerStockAmt - stockPercentage `  
`companyName - playerStockAmt - stockPercentage`  
`...`  

This may be redundant as this info can be seen in `/c user`  

## Stock Market  
  
`/c market`  
  
Pagination Title: Stock Market  
    
`companyName - marketStockAmt - stockAmt`  
`companyName - marketStockAmt - stockAmt`  
`companyName - marketStockAmt - stockAmt`  
`...`  

## Jobs

// TODO

## Economy

// TODO

## Trade

// TODO

## Loans?

// TODO

## Rules

Companies store cash to 10 decimal places (the rest are rounded), but only 2 decimal players are shown. The large amount of decimal places will be due to having to divide small amounts of money into lots of stocks.

