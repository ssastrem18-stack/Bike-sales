# Bike-sales

select Age_Group,
sum(Order_Quantity) as total_quantity
from sales
group by Age_Group;

select Sub_Category,
sum(Revenue) as Total_ventas,
sum(Cost)  as Total_costos,
sum(Profit) as Ganancia
from sales
group by Sub_Category
order by Total_ventas Desc
;

select Product, Year ,
sum(Revenue) as Total_ventas,
sum(Cost)  as Total_costos,
sum(Profit) as Ganancia
from sales
group by Product, Year
order by Year desc, Product asc
;

select country,
sum(Revenue) as Total_ventas
from sales
group by country;

select Country, state,
sum(Revenue) as Total_ventas
from sales
group by country, state
order by country;

select *
from sales
