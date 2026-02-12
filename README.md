-- Criando o Banco de Dados
CREATE DATABASE SistemaBiblioteca;
USE SistemaBiblioteca;

-- Tabela de Autores
CREATE TABLE Autores (
    id_autor INT PRIMARY KEY AUTO_INCREMENT,
    nome_autor VARCHAR(100) NOT NULL
);

-- Tabela de Livros (Relacionada aos Autores)
CREATE TABLE Livros (
    id_livro INT PRIMARY KEY AUTO_INCREMENT,
    titulo VARCHAR(150) NOT NULL,
    ano_publicacao INT,
    fk_autor INT,
    FOREIGN KEY (fk_autor) REFERENCES Autores(id_autor)
);

-- Tabela de Empréstimos
CREATE TABLE Emprestimos (
    id_emprestimo INT PRIMARY KEY AUTO_INCREMENT,
    data_saida DATE NOT NULL,
    data_devolucao_prevista DATE NOT NULL,
    fk_livro INT,
    FOREIGN KEY (fk_livro) REFERENCES Livros(id_livro)
);
