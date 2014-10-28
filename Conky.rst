Example for using Minion within a .conkyrc::

	${execi 10 minion list today }
	${execi 60 minion count today }
	${execi 60 minion count inbox }
	${execi 60 minion count urgent }
	${execi 60 minion count next}
	${execi 60 minion count soon }
	${execi 60 minion count important}
	${execi 60 minion count waiting }
