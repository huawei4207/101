# 克隆仓库
git clone https://github.com/pallets/flask.git

# 进入目录
cd flask

# 运行示例项目（假设已安装 Python 和 pip）
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
pip install -r requirements.txt
python examples/tutorial/flaskr/__init__.py
