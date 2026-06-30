# UAS TEKNIK COMPILASI

**Mata Kuliah:** Teknik Kompilasi  
**Dosen Pengampu:** AGUNG PERDANANTO S.Kom, M.Kom

- **Nama:** Muhammad Robby
- **NIM:** 231011400132
- **KELAS:** 06TPLE003
- **Program Studi:** S1 Teknik Informatika
- **Universitas:** Universitas Pamulang

## 1. Pilihan Konstruksi

Konstruksi sintaksis yang dipilih untuk diimplementasikan dalam UAS ini adalah **Perulangan (_Looping_) menggunakan struktur `While`**.

Struktur ini dipilih karena merepresentasikan salah satu kontrol alur (_control flow_) yang sangat krusial dalam bahasa pemrograman tingkat tinggi. Implementasi perulangan `While` memberikan gambaran yang jelas mengenai bagaimana proses evaluasi kondisi dilakukan di awal, bagaimana lompatan instruksi (_jumping instruction_) bekerja, serta bagaimana label dinamis dihasilkan pada tahapan _Three-Address Code_ (TAC).

## 2. Pattern (Pola Sintaksis)

Aturan sintaksis dan tata bahasa dari konstruksi `While` yang digunakan didefinisikan menggunakan pendekatan _Backus-Naur Form_ (BNF) sederhana sebagai berikut:

```text
<while_stmt>   ::= "while" "(" <condition> ")" "{" <statements> "}"
<condition>    ::= <identifier> <rel_op> <value>
<statements>   ::= <statement>
<statement>    ::= <identifier> "=" <expression>
<expression>   ::= <identifier> <arith_op> <value> | <value>
<rel_op>       ::= "<" | ">" | "<=" | ">=" | "==" | "!="
<arith_op>     ::= "+" | "-" | "*" | "/"
<identifier>   ::= [a-zA-Z][a-zA-Z0-9]*
<value>        ::= [0-9]+
```

---

## 3. Implementasi Kode

```python
import re
import json

class WhileLoopCompiler:
    def __init__(self, source_code):
        self.source_code = source_code
        self.label_counter = 1
        self.temp_counter = 1
        # Tabel Simbol Simulasi untuk Analisis Semantik
        self.symbol_table = {"count": "int", "limit": "int"}

    def new_label(self):
        lbl = f"L{self.label_counter}"
        self.label_counter += 1
        return lbl

    def new_temp(self):
        tmp = f"t{self.temp_counter}"
        self.temp_counter += 1
        return tmp

    def lexical_analysis(self):
        """Tahap 1: Analisis Leksikal - Memecah string input menjadi token"""
        clean_code = self.source_code
        for char in ['(', ')', '{', '}', '+', '-', '*', '/', '<', '>', '=']:
            clean_code = clean_code.replace(char, f" {char} ")
        # Menggabungkan operator relasional ganda
        clean_code = clean_code.replace("<  =", "<=").replace(">  =", ">=").replace("=  =", "==")
        tokens = clean_code.split()
        return tokens

    def syntax_analysis(self, tokens):
        """Tahap 2: Analisis Sintaksis - Membentuk Abstract Syntax Tree (AST)"""
        if not tokens:
            raise SyntaxError("Error Sintaksis: Kode sumber kosong.")
        if tokens[0] != 'while':
            raise SyntaxError("Error Sintaksis: Harus diawali dengan keyword 'while'.")
        try:
            open_paren = tokens.index('(')
            close_paren = tokens.index(')')
            open_brace = tokens.index('{')
            close_brace = tokens.index('}')
        except ValueError:
            raise SyntaxError("Error Sintaksis: Tanda kurung () atau {} tidak lengkap.")

        condition_tokens = tokens[open_paren + 1 : close_paren]
        body_tokens = tokens[open_brace + 1 : close_brace]

        if len(condition_tokens) < 3:
            raise SyntaxError("Error Sintaksis: Ekspresi kondisi tidak valid.")

        # === PROSES PEMBENTUKAN AST SESUAI KETENTUAN UAS ===
        ast = {
            "type": "WhileStatement",
            "condition": {
                "type": "BinaryExpression",
                "left": condition_tokens[0],
                "operator": condition_tokens[1],
                "right": condition_tokens[2]
            },
            "body": {
                "type": "BlockStatement",
                "statements": []
            }
        }

        # Parsing isi body menjadi node penugasan di dalam AST
        if '=' in body_tokens:
            eq_idx = body_tokens.index('=')
            target_var = body_tokens[eq_idx - 1]
            expression_tokens = body_tokens[eq_idx + 1:]

            assignment_node = {
                "type": "AssignmentStatement",
                "target": target_var,
                "expression": None
            }

            if len(expression_tokens) >= 3:
                assignment_node["expression"] = {
                    "type": "BinaryExpression",
                    "left": expression_tokens[0],
                    "operator": expression_tokens[1],
                    "right": expression_tokens[2]
                }
            else:
                assignment_node["expression"] = {
                    "type": "LiteralOrIdentifier",
                    "value": expression_tokens[0]
                }
            ast["body"]["statements"].append(assignment_node)

        return ast

    def semantic_analysis(self, ast):
        """Tahap 3: Analisis Semantik - Pengecekan berbasis Tabel Simbol lewat AST"""
        def validate_id(node_value):
            if str(node_value).isalpha():
                if node_value not in self.symbol_table:
                    raise NameError(f"Error Semantik: Variabel '{node_value}' belum dideklarasikan!")

        # Validasi komponen kondisi di AST
        cond = ast["condition"]
        validate_id(cond["left"])
        validate_id(cond["right"])

        # Validasi komponen statement di body AST
        for stmt in ast["body"]["statements"]:
            validate_id(stmt["target"])
            expr = stmt["expression"]
            if expr["type"] == "BinaryExpression":
                validate_id(expr["left"])
                validate_id(expr["right"])
            else:
                validate_id(expr["value"])
        return True

    def generate_tac(self, ast):
        """Tahap 4: Generasi Kode Antara (TAC) - Dibuat murni dari objek AST"""
        label_start = self.new_label()
        label_end = self.new_label()

        tac = []
        tac.append(f"{label_start}:")

        cond = ast["condition"]
        condition_str = f"{cond['left']} {cond['operator']} {cond['right']}"
        tac.append(f"ifFalse {condition_str} goto {label_end}")

        for stmt in ast["body"]["statements"]:
            target_var = stmt["target"]
            expr = stmt["expression"]

            if expr["type"] == "BinaryExpression":
                temp_var = self.new_temp()
                tac.append(f"{temp_var} = {expr['left']} {expr['operator']} {expr['right']}")
                tac.append(f"{target_var} = {temp_var}")
            else:
                tac.append(f"{target_var} = {expr['value']}")

        tac.append(f"goto {label_start}")
        tac.append(f"{label_end}:")
        return tac

# --- Blok Pengujian Pembuktian Eksekusi yang Benar ---
if __name__ == "__main__":
    source_input = "while (count < limit) { count = count + 1 }"
    compiler = WhileLoopCompiler(source_input)

    try:
        print("--- Output Simulasi Proses Kompilasi ---\n")
        print(f"Kode Sumber Input: {source_input}\n")

        # 1. Leksikal
        tokens = compiler.lexical_analysis()
        print(f"1. Hasil Analisis Leksikal (Tokens):\n{tokens}\n")

        # 2. Sintaksis (Menghasilkan AST)
        ast = compiler.syntax_analysis(tokens)
        print("2. Hasil Analisis Sintaksis (Abstract Syntax Tree / AST Terbentuk):")
        print(json.dumps(ast, indent=2))
        print()

        # 3. Semantik
        compiler.semantic_analysis(ast)
        print("3. Hasil Analisis Semantik:\n[Status] Sukses: Variabel tervalidasi pada Tabel Simbol.\n")

        # 4. Generasi TAC dari AST
        tac_result = compiler.generate_tac(ast)
        print("4. Hasil Generasi Kode Antara (TAC):")
        print("\n".join(tac_result))

    except Exception as e:
        print(f"[ERROR] Proses kompilasi gagal: {str(e)}")
```

## 4. Penjelasan & Dokumentas

### A. Tahap Analisis Leksikal (_Lexical Analysis_)

Fungsi `lexical_analysis()` memecah string mentah menjadi token terisolasi: `['while', '(', 'count', '<', 'limit', ')', '{', 'count', '=', 'count', '+', '1', '}']`. Proses ini mengelompokkan karakter serta membuang spasi kosong yang tidak diperlukan.

### B. Tahap Analisis Sintaksis (_Syntax Analysis_)

Fungsi `syntax_analysis()` memastikan urutan token sesuai dengan kaidah gramatikal BNF. Tahap ini memvalidasi kelengkapan pasangan tanda kurung `()` dan kurung kurawal `{}`.

### C. Tahap Analisis Semantik (_Semantic Analysis_)

Fungsi `semantic_analysis()` mencocokkan identifier dengan `Symbol Table` terdaftar (`count` dan `limit`), memastikan tipe data dan deklarasinya valid secara kontekstual.

### D. Tahap Generasi Kode Antara (_TAC_)

Tahap akhir memecah loop kompleks menjadi baris instruksi linear menggunakan lompatan bersyarat (`ifFalse`), tanpa syarat (`goto`), serta label penanda posisi (`L1`, `L2`).
