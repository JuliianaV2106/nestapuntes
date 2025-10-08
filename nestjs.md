# quiz

Tipo: Apuntes

## 📁 Estructura fina

```
src/
 ├─ app.module.ts
 ├─ main.ts
 ├─ authors/
 │   ├─ dto/
 │   │   ├─ create-author.dto.ts
 │   │   └─ update-author.dto.ts
 │   ├─ entities/
 │   │   └─ author.entity.ts
 │   ├─ authors.controller.ts
 │   ├─ authors.service.ts
 │   └─ authors.module.ts
 ├─ users/
 │   ├─ dto/
 │   │   ├─ create-user.dto.ts
 │   │   └─ update-user.dto.ts
 │   ├─ entities/
 │   │   └─ user.entity.ts
 │   ├─ users.controller.ts
 │   ├─ users.service.ts
 │   └─ users.module.ts
 └─ books/
     ├─ dto/
     │   ├─ create-book.dto.ts
     │   └─ update-book.dto.ts
     ├─ entities/
     │   └─ book.entity.ts
     ├─ books.controller.ts
     ├─ books.service.ts
     └─ books.module.ts

```

---

## 🧱 `main.ts`

```tsx
import { NestFactory } from '@nestjs/core';
import { AppModule } from './app.module';

async function bootstrap() {
  const app = await NestFactory.create(AppModule);
  await app.listen(3000);
  console.log(`🚀 App running on: http://localhost:3000`);
}
bootstrap();

```

---

## ⚙️ `app.module.ts`

```tsx
import { Module } from '@nestjs/common';
import { TypeOrmModule } from '@nestjs/typeorm';
import { BooksModule } from './books/books.module';
import { AuthorsModule } from './authors/authors.module';
import { UsersModule } from './users/users.module';

@Module({
  imports: [
    TypeOrmModule.forRoot({
      type: 'sqlite',
      database: 'biblioteca.db',
      autoLoadEntities: true,
      synchronize: true,
    }),
    BooksModule,
    AuthorsModule,
    UsersModule,
  ],
})
export class AppModule {}

```

---

## 📚 **Books**

### `books/entities/book.entity.ts`

```tsx
import { Entity, PrimaryGeneratedColumn, Column, ManyToOne } from 'typeorm';
import { Author } from '../../authors/entities/author.entity';

@Entity()
export class Book {
  @PrimaryGeneratedColumn()
  id: number;

  @Column()
  title: string;

  @Column({ default: true })
  available: boolean;

  @ManyToOne(() => Author, (author) => author.books, { eager: true })
  author: Author;
}

```

### `books/dto/create-book.dto.ts`

```tsx
export class CreateBookDto {
  title: string;
  available?: boolean;
  authorId: number;
}

```

### `books/dto/update-book.dto.ts`

```tsx
import { PartialType } from '@nestjs/mapped-types';
import { CreateBookDto } from './create-book.dto';

export class UpdateBookDto extends PartialType(CreateBookDto) {}

```

### `books/books.service.ts`

```tsx
import { Injectable } from '@nestjs/common';
import { InjectRepository } from '@nestjs/typeorm';
import { Repository } from 'typeorm';
import { Book } from './entities/book.entity';
import { CreateBookDto } from './dto/create-book.dto';
import { UpdateBookDto } from './dto/update-book.dto';

@Injectable()
export class BooksService {
  constructor(
    @InjectRepository(Book)
    private readonly bookRepository: Repository<Book>,
  ) {}

  findAll() {
    return this.bookRepository.find();
  }

  findOne(id: number) {
    return this.bookRepository.findOneBy({ id });
  }

  async create(dto: CreateBookDto) {
    const book = this.bookRepository.create(dto);
    return this.bookRepository.save(book);
  }

  async update(id: number, dto: UpdateBookDto) {
    await this.bookRepository.update(id, dto);
    return this.findOne(id);
  }

  async remove(id: number) {
    await this.bookRepository.delete(id);
  }
}

```

### `books/books.controller.ts`

```tsx
import { Controller, Get, Post, Patch, Delete, Param, Body } from '@nestjs/common';
import { BooksService } from './books.service';
import { CreateBookDto } from './dto/create-book.dto';
import { UpdateBookDto } from './dto/update-book.dto';

@Controller('books')
export class BooksController {
  constructor(private readonly booksService: BooksService) {}

  @Get()
  findAll() {
    return this.booksService.findAll();
  }

  @Get(':id')
  findOne(@Param('id') id: string) {
    return this.booksService.findOne(+id);
  }

  @Post()
  create(@Body() dto: CreateBookDto) {
    return this.booksService.create(dto);
  }

  @Patch(':id')
  update(@Param('id') id: string, @Body() dto: UpdateBookDto) {
    return this.booksService.update(+id, dto);
  }

  @Delete(':id')
  remove(@Param('id') id: string) {
    return this.booksService.remove(+id);
  }
}

```

### `books/books.module.ts`

```tsx
import { Module } from '@nestjs/common';
import { TypeOrmModule } from '@nestjs/typeorm';
import { BooksService } from './books.service';
import { BooksController } from './books.controller';
import { Book } from './entities/book.entity';

@Module({
  imports: [TypeOrmModule.forFeature([Book])],
  providers: [BooksService],
  controllers: [BooksController],
})
export class BooksModule {}

```

---

## ✍️ **Authors**

### `authors/entities/author.entity.ts`

```tsx
import { Entity, PrimaryGeneratedColumn, Column, OneToMany } from 'typeorm';
import { Book } from '../../books/entities/book.entity';

@Entity()
export class Author {
  @PrimaryGeneratedColumn()
  id: number;

  @Column()
  name: string;

  @OneToMany(() => Book, (book) => book.author)
  books: Book[];
}

```

### `authors/dto/create-author.dto.ts`

```tsx
export class CreateAuthorDto {
  name: string;
}

```

### `authors/dto/update-author.dto.ts`

```tsx
import { PartialType } from '@nestjs/mapped-types';
import { CreateAuthorDto } from './create-author.dto';

export class UpdateAuthorDto extends PartialType(CreateAuthorDto) {}

```

### `authors/authors.service.ts`

```tsx
import { Injectable } from '@nestjs/common';
import { InjectRepository } from '@nestjs/typeorm';
import { Repository } from 'typeorm';
import { Author } from './entities/author.entity';
import { CreateAuthorDto } from './dto/create-author.dto';
import { UpdateAuthorDto } from './dto/update-author.dto';

@Injectable()
export class AuthorsService {
  constructor(
    @InjectRepository(Author)
    private readonly authorRepository: Repository<Author>,
  ) {}

  findAll() {
    return this.authorRepository.find();
  }

  findOne(id: number) {
    return this.authorRepository.findOneBy({ id });
  }

  create(dto: CreateAuthorDto) {
    const author = this.authorRepository.create(dto);
    return this.authorRepository.save(author);
  }

  async update(id: number, dto: UpdateAuthorDto) {
    await this.authorRepository.update(id, dto);
    return this.findOne(id);
  }

  remove(id: number) {
    return this.authorRepository.delete(id);
  }
}

```

### `authors/authors.controller.ts`

```tsx
import { Controller, Get, Post, Patch, Delete, Param, Body } from '@nestjs/common';
import { AuthorsService } from './authors.service';
import { CreateAuthorDto } from './dto/create-author.dto';
import { UpdateAuthorDto } from './dto/update-author.dto';

@Controller('authors')
export class AuthorsController {
  constructor(private readonly authorsService: AuthorsService) {}

  @Get()
  findAll() {
    return this.authorsService.findAll();
  }

  @Get(':id')
  findOne(@Param('id') id: string) {
    return this.authorsService.findOne(+id);
  }

  @Post()
  create(@Body() dto: CreateAuthorDto) {
    return this.authorsService.create(dto);
  }

  @Patch(':id')
  update(@Param('id') id: string, @Body() dto: UpdateAuthorDto) {
    return this.authorsService.update(+id, dto);
  }

  @Delete(':id')
  remove(@Param('id') id: string) {
    return this.authorsService.remove(+id);
  }
}

```

### `authors/authors.module.ts`

```tsx
import { Module } from '@nestjs/common';
import { TypeOrmModule } from '@nestjs/typeorm';
import { AuthorsService } from './authors.service';
import { AuthorsController } from './authors.controller';
import { Author } from './entities/author.entity';

@Module({
  imports: [TypeOrmModule.forFeature([Author])],
  providers: [AuthorsService],
  controllers: [AuthorsController],
})
export class AuthorsModule {}

```

---

## 👤 **Users**

*(Sencillo, sin relaciones por ahora)*

### `users/entities/user.entity.ts`

```tsx
import { Entity, PrimaryGeneratedColumn, Column } from 'typeorm';

@Entity()
export class User {
  @PrimaryGeneratedColumn()
  id: number;

  @Column()
  name: string;

  @Column({ unique: true })
  email: string;
}

```

### `users/dto/create-user.dto.ts`

```tsx
export class CreateUserDto {
  name: string;
  email: string;
}

```

### `users/dto/update-user.dto.ts`

```tsx
import { PartialType } from '@nestjs/mapped-types';
import { CreateUserDto } from './create-user.dto';

export class UpdateUserDto extends PartialType(CreateUserDto) {}

```

### `users/users.service.ts`

```tsx
import { Injectable } from '@nestjs/common';
import { InjectRepository } from '@nestjs/typeorm';
import { Repository } from 'typeorm';
import { User } from './entities/user.entity';
import { CreateUserDto } from './dto/create-user.dto';
import { UpdateUserDto } from './dto/update-user.dto';

@Injectable()
export class UsersService {
  constructor(
    @InjectRepository(User)
    private readonly userRepository: Repository<User>,
  ) {}

  findAll() {
    return this.userRepository.find();
  }

  findOne(id: number) {
    return this.userRepository.findOneBy({ id });
  }

  create(dto: CreateUserDto) {
    const user = this.userRepository.create(dto);
    return this.userRepository.save(user);
  }

  async update(id: number, dto: UpdateUserDto) {
    await this.userRepository.update(id, dto);
    return this.findOne(id);
  }

  async remove(id: number) {
    await this.userRepository.delete(id);
  }
}

```

### `users/users.controller.ts`

```tsx
import { Controller, Get, Post, Patch, Delete, Param, Body } from '@nestjs/common';
import { UsersService } from './users.service';
import { CreateUserDto } from './dto/create-user.dto';
import { UpdateUserDto } from './dto/update-user.dto';

@Controller('users')
export class UsersController {
  constructor(private readonly usersService: UsersService) {}

  @Get()
  findAll() {
    return this.usersService.findAll();
  }

  @Get(':id')
  findOne(@Param('id') id: string) {
    return this.usersService.findOne(+id);
  }

  @Post()
  create(@Body() dto: CreateUserDto) {
    return this.usersService.create(dto);
  }

  @Patch(':id')
  update(@Param('id') id: string, @Body() dto: UpdateUserDto) {
    return this.usersService.update(+id, dto);
  }

  @Delete(':id')
  remove(@Param('id') id: string) {
    return this.usersService.remove(+id);
  }
}

```

### `users/users.module.ts`

```tsx
import { Module } from '@nestjs/common';
import { TypeOrmModule } from '@nestjs/typeorm';
import { UsersService } from './users.service';
import { UsersController } from './users.controller';
import { User } from './entities/user.entity';

@Module({
  imports: [TypeOrmModule.forFeature([User])],
  providers: [UsersService],
  controllers: [UsersController],
})
export class UsersModule {}

```

---

💡 **Listo para ejecutar:**

```bash
npm install @nestjs/typeorm typeorm sqlite3
npm run start:dev

```

Luego prueba:

- `GET /books`
- `POST /books`
- `GET /authors`
- `POST /users`

Así no tienes que copiar archivo por archivo.

## 🚀 **1. Crear el proyecto desde cero**

```bash
npm i -g @nestjs/cli
nest new biblioteca
cd biblioteca
npm run start:dev

```

---

## 🧩 **2. Crear módulos base**

Vamos a generar tres módulos principales:

```bash
nest g module authors
nest g module users
nest g module books

```

Y sus controladores y servicios:

```bash
nest g controller authors
nest g service authors

nest g controller users
nest g service users

nest g controller books
nest g service books

```

---

## 🗂️ **3. Estructura de carpetas esperada**

```
src/
 ├─ authors/
 │   ├─ dto/
 │   │   ├─ create-author.dto.ts
 │   │   └─ update-author.dto.ts
 │   ├─ entities/
 │   │   └─ author.entity.ts
 │   ├─ authors.controller.ts
 │   ├─ authors.service.ts
 │   └─ authors.module.ts
 ├─ users/
 │   ├─ dto/
 │   │   ├─ create-user.dto.ts
 │   │   └─ update-user.dto.ts
 │   ├─ entities/
 │   │   └─ user.entity.ts
 │   ├─ users.controller.ts
 │   ├─ users.service.ts
 │   └─ users.module.ts
 ├─ books/
 │   ├─ dto/
 │   │   ├─ create-book.dto.ts
 │   │   └─ update-book.dto.ts
 │   ├─ entities/
 │   │   └─ book.entity.ts
 │   ├─ books.controller.ts
 │   ├─ books.service.ts
 │   └─ books.module.ts
 └─ app.module.ts

```

---

## 📘 **4. Entidades**

### **author.entity.ts**

```tsx
import { Entity, PrimaryGeneratedColumn, Column, OneToMany } from 'typeorm';
import { Book } from '../../books/entities/book.entity';

@Entity()
export class Author {
  @PrimaryGeneratedColumn()
  id: number;

  @Column()
  name: string;

  @OneToMany(() => Book, (book) => book.author)
  books: Book[];
}

```

---

### **user.entity.ts**

```tsx
import { Entity, PrimaryGeneratedColumn, Column } from 'typeorm';

@Entity()
export class User {
  @PrimaryGeneratedColumn()
  id: number;

  @Column()
  name: string;

  @Column({ unique: true })
  email: string;
}

```

---

### **book.entity.ts**

```tsx
import { Entity, PrimaryGeneratedColumn, Column, ManyToOne } from 'typeorm';
import { Author } from '../../authors/entities/author.entity';

@Entity()
export class Book {
  @PrimaryGeneratedColumn()
  id: number;

  @Column()
  title: string;

  @Column({ default: true })
  available: boolean;

  @ManyToOne(() => Author, (author) => author.books, { eager: true })
  author: Author;
}

```

---

## 🧾 **5. DTOs**

### **create-book.dto.ts**

```tsx
export class CreateBookDto {
  title: string;
  available?: boolean;
  authorId: number;
}

```

### **update-book.dto.ts**

```tsx
import { PartialType } from '@nestjs/mapped-types';
import { CreateBookDto } from './create-book.dto';

export class UpdateBookDto extends PartialType(CreateBookDto) {}

```

👉 Igual estructura para `users` y `authors` (solo cambian los campos).

---

## ⚙️ **6. app.module.ts**

```tsx
import { Module } from '@nestjs/common';
import { TypeOrmModule } from '@nestjs/typeorm';
import { BooksModule } from './books/books.module';
import { AuthorsModule } from './authors/authors.module';
import { UsersModule } from './users/users.module';

@Module({
  imports: [
    TypeOrmModule.forRoot({
      type: 'sqlite',
      database: 'biblioteca.db',
      autoLoadEntities: true,
      synchronize: true,
    }),
    BooksModule,
    AuthorsModule,
    UsersModule,
  ],
})
export class AppModule {}

```

---

## 🧠 **7. Servicio de libros**

```tsx
import { Injectable } from '@nestjs/common';
import { InjectRepository } from '@nestjs/typeorm';
import { Repository } from 'typeorm';
import { Book } from './entities/book.entity';
import { CreateBookDto } from './dto/create-book.dto';
import { UpdateBookDto } from './dto/update-book.dto';

@Injectable()
export class BooksService {
  constructor(
    @InjectRepository(Book)
    private readonly bookRepository: Repository<Book>,
  ) {}

  findAll() {
    return this.bookRepository.find();
  }

  findOne(id: number) {
    return this.bookRepository.findOneBy({ id });
  }

  async create(dto: CreateBookDto) {
    const book = this.bookRepository.create(dto);
    return this.bookRepository.save(book);
  }

  async update(id: number, dto: UpdateBookDto) {
    await this.bookRepository.update(id, dto);
    return this.findOne(id);
  }

  async remove(id: number) {
    await this.bookRepository.delete(id);
  }
}

```

---

## 🧭 **8. Controlador de libros**

```tsx
import { Controller, Get, Post, Patch, Delete, Param, Body } from '@nestjs/common';
import { BooksService } from './books.service';
import { CreateBookDto } from './dto/create-book.dto';
import { UpdateBookDto } from './dto/update-book.dto';

@Controller('books')
export class BooksController {
  constructor(private readonly booksService: BooksService) {}

  @Get()
  findAll() {
    return this.booksService.findAll();
  }

  @Get(':id')
  findOne(@Param('id') id: string) {
    return this.booksService.findOne(+id);
  }

  @Post()
  create(@Body() dto: CreateBookDto) {
    return this.booksService.create(dto);
  }

  @Patch(':id')
  update(@Param('id') id: string, @Body() dto: UpdateBookDto) {
    return this.booksService.update(+id, dto);
  }

  @Delete(':id')
  remove(@Param('id') id: string) {
    return this.booksService.remove(+id);
  }
}

```

---

## ✅ **9. Para ejecutar todo**

```bash
npm install @nestjs/typeorm typeorm sqlite3
npm run start:dev

```

API base lista en:

```
GET    /books
GET    /books/:id
POST   /books
PATCH  /books/:id
DELETE /books/:id

```

---

¿Quieres que te genere este mismo proyecto como **código completo (todo en archivos)** para que puedas copiarlo directo a Visual Studio Code y probarlo antes del taller?

Puedo entregártelo listo para copiar y pegar en la carpeta `src/`.