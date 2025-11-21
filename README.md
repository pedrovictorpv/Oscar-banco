# Oscar-banco

 1. Atualize os registros da tabela com os dados do Oscar 2025

sql
INSERT INTO indicados_ao_oscar (ano_filmagem, ano_cerimonia, cerimonia, categoria, nome_do_indicado, nome_do_filme, vencedor)
VALUES (2024, 2025, 97, 'BEST PICTURE', 'Nome Produção', 'Nome Filme', 'false');


2. Qual o total de registros na tabela indicados?

R:10891


sql
SELECT COUNT(*) FROM indicados_ao_oscar;


---
3. Qual o número de indicações por categoria agrupadas por categoria?

R: 2

sql
SELECT categoria, COUNT(*) AS total_indicacoes
FROM indicados_ao_oscar
GROUP BY categoria
ORDER BY total_indicacoes DESC;


4. Quantas vezes Natalie Portman foi indicada ao Oscar?

R: 3 vezes
sql
SELECT COUNT(*) 
FROM indicados_ao_oscar 
WHERE nome_do_indicado LIKE '%Natalie Portman%';



 5. Quantos Oscars Natalie Portman ganhou?

R: 1 vez

sql
SELECT COUNT(*) 
FROM indicados_ao_oscar 
WHERE nome_do_indicado LIKE '%Natalie Portman%' AND vencedor = 'true';


 6. Quantas vezes Viola Davis foi indicada ao Oscar?

R: 4 vezes

sql
SELECT COUNT(*) 
FROM indicados_ao_oscar 
WHERE nome_do_indicado LIKE '%Viola Davis%';


7. Quantos Oscars Viola Davis ganhou?

R: 1 vez

sql
SELECT COUNT(*) 
FROM indicados_ao_oscar 
WHERE nome_do_indicado LIKE '%Viola Davis%' AND vencedor = 'true';


8. Amy Adams já ganhou algum Oscar?

R: Não

sql
SELECT COUNT(*) 
FROM indicados_ao_oscar 
WHERE nome_do_indicado LIKE '%Amy Adams%' AND vencedor = 'true';


sql
SELECT nome_do_indicado, COUNT(*) AS indicacoes
FROM indicados_ao_oscar
WHERE categoria LIKE '%ACTOR%' OR categoria LIKE '%ACTRESS%'
GROUP BY nome_do_indicado
HAVING COUNT(*) > 1
ORDER BY indicacoes DESC;

10. A série de filmes Toy Story ganhou Oscars em quais anos?

R: 1996, 2011, 2020

sql
SELECT ano_cerimonia 
FROM indicados_ao_oscar
WHERE nome_do_filme LIKE '%Toy Story%' AND vencedor = 'true';


11. A partir de que ano a categoria "ACTRESS" deixa de existir?

R: 1976 

sql
SELECT MAX(ano_cerimonia)
FROM indicados_ao_oscar
WHERE categoria = 'ACTRESS';


12. Quem ganhou o primeiro Oscar para Melhor Atriz? Em que ano?

R: Janet Gaynor em 1928

sql
SELECT nome_do_indicado, ano_cerimonia
FROM indicados_ao_oscar
WHERE categoria = 'ACTRESS' AND vencedor = 'true'
ORDER BY ano_cerimonia ASC
LIMIT 1;

13. No campo "vencedor", altere todos os valores com "true" para 1 e todos os "false" para 0

sql
UPDATE indicados_ao_oscar SET vencedor = '1' WHERE vencedor = 'true';
UPDATE indicados_ao_oscar SET vencedor = '0' WHERE vencedor = 'false';


14. Em qual edição do Oscar "Crash" concorreu?

R:  (2006)

sql
SELECT DISTINCT cerimonia
FROM indicados_ao_oscar
WHERE nome_do_filme LIKE '%Crash%';


 15. O filme Central do Brasil aparece no Oscar?

R: Não

sql
SELECT * 
FROM indicados_ao_oscar
WHERE nome_do_filme LIKE '%Central do Brasil%';


16. Inclua no banco 3 filmes que nunca foram nomeados ao Oscar, mas que merecem ser

sql
INSERT INTO indicados_ao_oscar (ano_filmagem, ano_cerimonia, cerimonia, categoria, nome_do_indicado, nome_do_filme, vencedor)
VALUES 
(1994, 1995, 67, 'BEST PICTURE', 'Shawshank Redemption', 'Um Sonho de Liberdade', '0'),
(2001, 2002, 74, 'BEST PICTURE', 'David Lynch', 'Cidade dos Sonhos', '0'),
(1999, 2000, 72, 'BEST PICTURE', 'Jim Carrey', 'O Show de Truman', '0');

17. Denzel Washington já ganhou algum Oscar?

R: Sim, 2

sql
SELECT COUNT(*) 
FROM indicados_ao_oscar 
WHERE nome_do_indicado LIKE '%Denzel Washington%' AND vencedor = '1';
