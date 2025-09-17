# FastAPI Project Setup with Poetry & Alembic

## 1️⃣ **Install Dependencies**

First, install the required dependencies for FastAPI, Uvicorn, AsyncPG (PostgreSQL), Pydantic, Python-dotenv (for environment variables), and Google Generative AI:

```bash
# Add FastAPI, Uvicorn, AsyncPG, Pydantic, and Google Generative AI
poetry add fastapi uvicorn asyncpg pydantic python-dotenv google-generativeai

# Optional (for dev purposes)
poetry add --dev black isort pytest



mdp_server/
├── pyproject.toml
├── README.md
├── src/
│   └── mdp_server/
│       ├── __init__.py
│       ├── main.py
│       ├── config.py
│       ├── database.py
│       ├── models.py
│       ├── services/
│       │   ├── __init__.py
│       │   ├── sql_generator.py
│       │   └── query_executor.py
│       └── routers/
│           ├── __init__.py
│           └── query_router.py


3️⃣ Configure Entry Point in pyproject.toml

In your pyproject.toml, set up a script section to easily start the app via Poetry:

[tool.poetry.scripts]
start = "mdp_server.main:app"


This will allow you to run your FastAPI app with:

poetry run start



│       │   ├── sql_generator.py
│       │   └── query_executor.py
│       └── routers/
│           ├── __init__.py
│           └── query_router.py
3️⃣ Configure Entry Point in pyproject.toml
In your pyproject.toml, set up a script section to easily start the app via Poetry:

toml
Copy code
[tool.poetry.scripts]
start = "mdp_server.main:app"
This will allow you to run your FastAPI app with:

bash
Copy code
poetry run start
4️⃣ Setup Database with Alembic
To handle database migrations with Alembic:

Install Alembic:

bash
Copy code
poetry add alembic
Initialize Alembic:

bash
Copy code
poetry run alembic init alembic
Update the alembic.ini file to match your database settings. In the sqlalchemy.url section, add the connection string for your database:

ini
Copy code
sqlalchemy.url = postgresql+asyncpg://user:password@localhost/dbname
Update the env.py file inside the alembic folder to include the async engine setup. Replace the synchronous engine creation with asynchronous:

python
Copy code
from alembic import context
from sqlalchemy import engine_from_config, pool
from sqlalchemy.ext.asyncio import create_async_engine
from yourapp import models

# Create an async engine
engine = create_async_engine(
    context.config.get_main_option("sqlalchemy.url"), poolclass=pool.NullPool
)

# Use async connection in the context
def run_migrations_online():
    connectable = engine.connect()
    context.configure(connection=connectable, target_metadata=models.Base.metadata)
    with context.begin_transaction():
        context.run_migrations()
Add migration scripts as you modify your database models with Alembic’s CLI:

bash
Copy code
poetry run alembic revision --autogenerate -m "Add new table"
poetry run alembic upgrade head
5️⃣ Running the Application
You can run your FastAPI app using Uvicorn with the following command:

With Poetry shell activated:

bash
Copy code
poetry shell
uvicorn mdp_server.main:app --reload
Without Poetry shell:

bash
Copy code
poetry run uvicorn mdp_server.main:app --reload
6️⃣ Using Environment Variables
Store sensitive data like DB credentials in a .env file, and load them using python-dotenv:

Create a .env file in the root of your project:

ini
Copy code
DATABASE_URL=postgresql+asyncpg://user:password@localhost/dbname
SECRET_KEY=mysecretkey
In your config.py, load these environment variables:

python
Copy code
from dotenv import load_dotenv
import os

load_dotenv()

DATABASE_URL = os.getenv("DATABASE_URL")
SECRET_KEY = os.getenv("SECRET_KEY")
