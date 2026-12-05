Comandos Automação Shell Render:

    python manage.py pregerar_relatorios_mensais --sobrescrever --permitir-lotes-incompletos
    python manage.py enviar_email_mensal
    python manage.py auditar_ciclo

# Verificar se os arquivos PDF já existem

    python -c "
    import os
    from pathlib import Path

    pasta = Path('/opt/render/project/src/media/relatorios_mensais/')
    if pasta.exists():
        # Procura a pasta mais recente ou lista todas as subpastas/arquivos
        subpastas = [p for p in pasta.iterdir() if p.is_dir()]
        print('Subpastas encontradas:', [p.name for p in subpastas])
        
        # Se quiser listar os PDFs de uma data específica (ex: 2026-10-15)
        data_alvo = pasta / '2026-10-15'
        if data_alvo.exists():
            pdfs = list(data_alvo.glob('*.pdf'))
            print(f'Total de PDFs encontrados em {data_alvo.name}: {len(pdfs)}')
            for pdf in pdfs[:5]: # Mostra os 5 primeiros
                print(' -', pdf.name)
        else:
            print('A pasta da data específica ainda não existe.')
    else:
        print('O caminho principal não existe.')
    "