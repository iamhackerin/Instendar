import React, { useState, useCallback, useRef, useEffect } from 'react';
import { MOCK_CURRENT_USER } from '../constants';
import { generateCaptionFromImage } from '../services/geminiService';
import { LoadingSpinner } from './LoadingSpinner';
import { Icon } from './Icon';

interface CreatePostModalProps {
  onClose: () => void;
  onCreatePost: (caption: string, imageUrl: string) => void;
}

export const CreatePostModal: React.FC<CreatePostModalProps> = ({ onClose, onCreatePost }) => {
  const [imageFile, setImageFile] = useState<File | null>(null);
  const [imagePreviewUrl, setImagePreviewUrl] = useState<string | null>(null);
  const [caption, setCaption] = useState('');
  const [isGenerating, setIsGenerating] = useState(false);
  const [error, setError] = useState<string | null>(null);
  const fileInputRef = useRef<HTMLInputElement>(null);

  // Memory-leak safe object URL management
  useEffect(() => {
    if (!imageFile) {
      setImagePreviewUrl(null);
      return;
    }

    const objectUrl = URL.createObjectURL(imageFile);
    setImagePreviewUrl(objectUrl);

    // Clean up the object URL when the component unmounts or the file changes
    return () => URL.revokeObjectURL(objectUrl);
  }, [imageFile]);

  const handleFileChange = (event: React.ChangeEvent<HTMLInputElement>) => {
    const file = event.target.files?.[0];
    if (file) {
      setImageFile(file);
    }
  };

  const fileToBase64 = (file: File): Promise<string> => {
    return new Promise((resolve, reject) => {
      const reader = new FileReader();
      reader.readAsDataURL(file);
      reader.onload = () => {
        const result = reader.result as string;
        // remove "data:image/jpeg;base64," part
        resolve(result.split(',')[1]);
      };
      reader.onerror = (error) => reject(error);
    });
  };

  const handleGenerateCaption = useCallback(async () => {
    if (!imageFile) return;
    setIsGenerating(true);
    setError(null);
    try {
      const imageBase64 = await fileToBase64(imageFile);
      const generatedCaption = await generateCaptionFromImage(imageBase64, imageFile.type);
      setCaption(generatedCaption);
    } catch (err) {
      setError(err instanceof Error ? err.message : "An unknown error occurred.");
    } finally {
      setIsGenerating(false);
    }
  }, [imageFile]);

  const handleSubmit = (e: React.FormEvent) => {
    e.preventDefault();
    if (imageFile && imagePreviewUrl && caption) {
      onCreatePost(caption, imagePreviewUrl);
    }
  };

  return (
    <div
      className="fixed inset-0 bg-black bg-opacity-70 z-40 flex items-center justify-center p-4"
      onClick={onClose}
    >
      <div
        className="bg-white rounded-lg shadow-lg p-6 max-w-lg w-full relative"
        onClick={e => e.stopPropagation()}
      >
        <button
          onClick={onClose}
          className="absolute top-2 right-2 text-gray-500 hover:text-gray-700"
        >
          <Icon name="close" />
        </button>
        <h2 className="text-xl font-semibold mb-4">Create Post</h2>
        {error && <p className="text-red-500 mb-4">{error}</p>}
        <form onSubmit={handleSubmit} className="flex flex-col gap-4">
          <label htmlFor="file-upload" className="block text-sm font-medium text-gray-700">
            Upload Image
          </label>
          <div className="flex items-center gap-2">
            <input
              type="file"
              id="file-upload"
              ref={fileInputRef}
              accept="image/*"
              className="hidden"
              onChange={handleFileChange}
            />
            <button
              type="button"
              onClick={() => fileInputRef.current?.click()}
              className="px-4 py-2 bg-blue-600 text-white rounded hover:bg-blue-700"
            >
              Choose Image
            </button>
            {imagePreviewUrl && (
              <img
                src={imagePreviewUrl}
                alt="Preview"
                className="w-16 h-16 object-cover rounded border"
              />
            )}
          </div>

          {imageFile && (
            <div className="flex items-center gap-2">
              <button
                type="button"
                onClick={handleGenerateCaption}
                disabled={isGenerating}
                className="px-3 py-1 bg-green-600 text-white rounded hover:bg-green-700 flex items-center"
              >
                {isGenerating ? <LoadingSpinner className="w-4 h-4 mr-2" /> : <Icon name="magic" className="w-4 h-4 mr-2" />}
                Generate Caption
              </button>
              {imageFile && (
                <span className="text-xs text-gray-500">{imageFile.name}</span>
              )}
            </div>
          )}

          <textarea
            value={caption}
            onChange={e => setCaption(e.target.value)}
            placeholder="Write a caption..."
            className="border rounded p-2 min-h-[60px]"
            required
          />

          <div className="flex justify-end gap-2">
            <button
              type="button"
              onClick={onClose}
              className="px-4 py-2 bg-gray-300 text-gray-700 rounded hover:bg-gray-400"
            >
              Cancel
            </button>
            <button
              type="submit"
              disabled={!imageFile || !caption}
              className="px-4 py-2 bg-blue-600 text-white rounded hover:bg-blue-700"
            >
              Post
            </button>
          </div>
        </form>
      </div>
    </div>
  );
};
