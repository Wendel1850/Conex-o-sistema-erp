
# Conex-o-sistema-erp
import sqlite3

# Conectar ao banco de dados
conn = sqlite3.connect('estoque.db')
cursor = conn.cursor()

# Criar tabela de produtos
cursor.execute('''
    CREATE TABLE produtos (
        id INTEGER PRIMARY KEY,
        nome TEXT NOT NULL,
        quantidade INTEGER NOT NULL
    );
''')

# Inserir produtos
def inserir_produto(nome, quantidade):
    cursor.execute('INSERT INTO produtos (nome, quantidade) VALUES (?, ?)', (nome, quantidade))
    conn.commit()

# Consultar produtos
def consultar_produtos():
    cursor.execute('SELECT * FROM produtos')
    return cursor.fetchall()

# Atualizar produtos
def atualizar_produto(id, nome, quantidade):
    cursor.execute('UPDATE produtos SET nome = ?, quantidade = ? WHERE id = ?', (nome, quantidade, id))
    conn.commit()

# Fechar conexão
conn.close()
