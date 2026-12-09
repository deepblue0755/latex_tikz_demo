BUILD_DIR := build
PDF_NAME := knowledge_asset_model
PDF := $(BUILD_DIR)/$(PDF_NAME).pdf
SOURCES := main.tex model_layout.tex content_zh.tex content_en.tex
LATEX := xelatex
LATEX_FLAGS := -interaction=nonstopmode -halt-on-error -file-line-error
.PHONY: all help preview clean
all: $(PDF)
$(PDF): $(SOURCES)
	mkdir -p $(BUILD_DIR)
	$(LATEX) $(LATEX_FLAGS) -jobname=$(PDF_NAME) -output-directory=$(BUILD_DIR) main.tex
preview: $(PDF)
	pdftocairo -r 150 -png $(PDF) $(BUILD_DIR)/$(PDF_NAME)
help:
	@echo 'make         Build bilingual standalone PDF (Chinese, English)'
	@echo 'make preview Render both pages to PNG'
	@echo 'make clean   Remove build outputs'
clean:
	rm -rf $(BUILD_DIR)
