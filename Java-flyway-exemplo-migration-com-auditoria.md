```java
-- Criar sequência para a tabela tb_###
CREATE SEQUENCE gat.seq_###
    START WITH 1
    INCREMENT BY 1
    NO MINVALUE
    NO MAXVALUE
    CACHE 1;

-- Criar tabela tb_###
CREATE TABLE gat.tb_### (
    id_### INT8 NOT NULL DEFAULT nextval('gat.seq_###'),
	
	
    cnpj VARCHAR(14) NOT NULL,
    razao_social VARCHAR(100) NOT NULL,
    sigla VARCHAR(10) NOT NULL,
    cep INT8 NOT NULL,
    logradrouro VARCHAR(100) NOT NULL,
    numero INT8 NOT NULL,
    complemento VARCHAR(30) NOT NULL,
    bairro VARCHAR(50) NOT NULL,
    municipio VARCHAR(100) NOT NULL,
    uf VARCHAR(2) NOT NULL,
    dh_cadastro TIMESTAMP NOT NULL,
    status BOOLEAN NOT NULL,
	
	
    CONSTRAINT pk_tb_### PRIMARY KEY (id_###)
);

-- Criar tabela tb_###_aud
CREATE TABLE gat_auditoria.tb_###_aud (
    id_### int8 NOT NULL,
	
    id_auditoria int8 NOT NULL,
    operacao int2 NOT NULL,
	
	
    cnpj VARCHAR(14) NOT NULL,
    razao_social VARCHAR(100) NOT NULL,
    sigla VARCHAR(10) NOT NULL,
    cep INT8 NOT NULL,
    logradrouro VARCHAR(100) NOT NULL,
    numero INT8 NOT NULL,
    complemento VARCHAR(30) NOT NULL,
    bairro VARCHAR(50) NOT NULL,
    municipio VARCHAR(100) NOT NULL,
    uf VARCHAR(2) NOT NULL,
    dh_cadastro TIMESTAMP NOT NULL,
    status BOOLEAN NOT NULL,
	
	
    CONSTRAINT pk_tb_###_aud PRIMARY KEY (id_idioma, id_auditoria),
    CONSTRAINT fk_tb_###_aud_id_auditoria FOREIGN KEY (id_auditoria) REFERENCES gat_auditoria.tb_auditoria(id_auditoria)
);

```