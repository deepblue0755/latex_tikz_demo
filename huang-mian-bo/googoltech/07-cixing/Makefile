OUTPUT_DIR := ./build
SOURCES := $(shell find ./ -maxdepth 1 -type f -name "*.tex")
SOURCES := $(notdir $(SOURCES))
PDFS := $(patsubst %.tex, %.pdf, $(SOURCES))
PNGS := $(patsubst %.tex, %.png, $(SOURCES))
PDFS := $(addprefix $(OUTPUT_DIR)/, $(PDFS))
PNGS := $(addprefix $(OUTPUT_DIR)/, $(PNGS))

FLAGS+=-file-line-error
FLAGS+=-halt-on-error
FLAGS+=-output-directory=$(OUTPUT_DIR)
FLAGS+=-interaction=nonstopmode

all: $(PDFS) $(PNGS)
$(PDFS) : | mkdir

$(OUTPUT_DIR)/%.pdf: %.tex
	xelatex $(FLAGS) $<

$(OUTPUT_DIR)/%.png: $(OUTPUT_DIR)/%.pdf
	pdftoppm -png -r 300 -f 1  -l 1 -singlefile $< $(basename $@)


.PHONY: debug mkdir clean
clean:
	$(RM) $(OUTPUT_DIR)/*

mkdir:
	@mkdir -p $(OUTPUT_DIR)
debug:
	@echo $(PDFS)
	@echo $(OUTPUT_DIR)
	@echo $(SOURCES)
