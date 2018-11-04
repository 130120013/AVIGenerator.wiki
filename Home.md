Welcome to the AVIGenerator wiki!
If you are here, you need the implementation of **A UNCOMPRESSED AVI without sounds** (without OpenDML AVI format file extentions).
The References:
1. https://docs.microsoft.com/en-us/windows/desktop/directshow/avi-riff-file-reference - the main AVI guide
2. http://abdelrahmanhamed.blogspot.com/2006/09/avi-file-format.html - some info about chunks of the 'movi' list.
3. https://www.fourcc.org/codecs.php - codecs (if you need a compressed AVI)
4. https://www.sno.phy.queensu.ca/~phil/exiftool/TagNames/RIFF.html - RIFF Tags

The section 1: The common structure of AVI
The follow structure was implemented in this project:
[https://d.radikal.ru/d30/1811/89/868520aa3fa1.png](AVI RIFF file structure)

2 base structures: chunks and lists.

       

    struct Chunk
    {
		Chunk() = default;
		Chunk(std::uint8_t* pBuf, std::uint32_t offset = 0) :m_ptr(pBuf + offset) {}

		inline std::uint32_t& chunk_id() const
		{
			return *reinterpret_cast<std::uint32_t*>(this->data());
		}
		inline std::uint32_t& chunk_size() const
		{
			return *reinterpret_cast<std::uint32_t*>(this->data() + 4);
		}
		inline std::uint8_t* chunk_data() const
		{
			return this->data() + 8;
		}
		inline std::uint8_t* data() const
		{
			return m_ptr;
		}
		inline std::size_t size() const
		{
			return STRUCT_SIZE;
		}
		static constexpr std::size_t STRUCT_SIZE = 8;
        private:
		std::uint8_t* m_ptr = nullptr;
    };
       
Chunk_id() returns FOURCC ID of chunk [4]. Use constexpr auto make_fcc(const char(&fcc_str)[N]) to convert tag name to hex value. chunk_size() returns the size of chunk data (without chunk_id and chunk_size). chunk_data() returns a pointer to the memory which filled in binary data. size() returns a field STRUCT_SIZE - size of all fields of a structure (4 bytes for chunk_id + 4 bytes for chunk_size). Every field is represented in binary data format and stored in m_ptr (use data() to get this field).   